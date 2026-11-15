<!--
RASCUNHO da NOVA página "Desempenho" da wiki (não publicado).
Conferido no código (branch development): menu de configurações gráficas (sombras, densidade de pixels, contador de FPS,
"Salvar e recarregar o mapa"), densidades auto/baixa/média/alta, regra de detecção, sombras com autoUpdate desligado,
contador de FPS (só FPS), hook de cache. Sem números de desempenho, de triângulos ou de tamanhos, de propósito.
A CONFIRMAR: a frase sobre onde está o custo (vem dos testes do J7) e o arredondamento do deviceMemory.
-->

# Desempenho

Esta página reúne o que influencia o desempenho do mapa interativo, o que o visitante pode ajustar e como medir mudanças. O mapa é a parte mais pesada do sistema e precisa funcionar em celulares simples, onde a placa de vídeo costuma ser o limite.

> [!NOTE]
> Nos testes feitos em aparelhos de menor capacidade, o maior custo estava em **desenhar pixels** (sombras e densidade de pixels), e não na quantidade de triângulos da cena. Por isso as configurações gráficas atuam nesses dois pontos.

## Configurações gráficas do visitante

O botão **Configurações gráficas** do mapa permite:

| Opção | Efeito |
|---|---|
| Sombras | Liga ou desliga as sombras. Desligar deixa o mapa mais leve em aparelhos simples |
| Densidade de pixels | Automática, baixa, média ou alta. Quanto menor, menos pixels a placa de vídeo precisa desenhar |
| Contador de FPS | Mostra quantos quadros por segundo o mapa está desenhando |

As escolhas ficam salvas no navegador (*local storage*). Para valerem, é preciso usar **Salvar e recarregar o mapa**, porque o renderizador é criado de novo com as novas opções.

## Escolha automática da densidade de pixels

Com a opção **Automática**, o mapa decide a densidade ao abrir:
- poucos núcleos ou pouca memória: densidade **baixa**;
- tela de toque: densidade **média**;
- demais casos: densidade **alta**.

Os limites de núcleos e de memória estão em `src/constants/virtual-map-graphics-constants.ts` (`VIRTUAL_MAP_LOW_END_DEVICE`). A densidade final nunca passa da densidade real da tela e tem um teto (`VIRTUAL_MAP_MAX_PIXEL_RATIO`).

> [!WARNING]
> A detecção tem limites:
> - `navigator.deviceMemory` só existe em **contexto seguro** (HTTPS ou `localhost`). Em HTTP por IP, o valor vem vazio e só os núcleos contam.
> - A memória é informada de forma **arredondada** (em potências de dois, com teto), então aparelhos com mais memória podem aparecer como mais simples do que são.
> - Núcleos e memória não distinguem aparelhos de desempenho muito diferente. Com os limites atuais, o critério de memória é amplo: aparelhos potentes que informam 4 GB também recebem a densidade baixa. A heurística erra para o lado seguro (menos nitidez, mais desempenho) e o visitante pode subir a densidade no menu. Ajustar os limites é uma opção futura, assim como medir o FPS na abertura para decidir.

## Sombras estáticas

As sombras são calculadas uma vez, depois que os modelos carregam, e não a cada quadro (`shadowMap.autoUpdate` desligado). Isso reduz bastante o custo por quadro, mas tem uma consequência: **mover uma entidade depois do carregamento não atualiza a sombra**.

## Como medir uma mudança

1. Ative o **Contador de FPS** nas configurações gráficas.
2. Use sempre o **mesmo aparelho, o mesmo navegador e a mesma versão**, e compare a configuração antes e depois.
3. Meça em dois momentos: com a câmera parada e girando a câmera.
4. Descarte os primeiros segundos (compilação de *shaders* e coleta de lixo) e repita a medição mais de uma vez; os valores variam.
5. Lembre que a taxa de atualização da tela limita o FPS observável.

### Script de medição no console

O contador da tela serve para olhar o FPS a olho. Para medir com mais rigor (média, pior caso e percentis), cole o *script* abaixo no console do navegador, de preferência no aparelho real, com depuração remota por USB (`chrome://inspect`, no computador). Ele não depende do código do projeto.

```js
// Uso: cole no console e rode  await fpsRun("repouso", 15000)
window.fpsRun = (label, durationMs = 15000) =>
  new Promise((resolve) => {
    console.log(`GO: ${label} (${durationMs / 1000} s)`);
    const deltas = [];
    let last = null;
    const start = performance.now();
    const tick = (t) => {
      if (last !== null) deltas.push(t - last);
      last = t;
      if (t - start < durationMs) return requestAnimationFrame(tick);
      const sorted = [...deltas].sort((a, b) => a - b);
      const pct = (p) => sorted[Math.min(sorted.length - 1, Math.floor(p * sorted.length))];
      const total = deltas.reduce((s, d) => s + d, 0);
      const row = {
        label,
        frames: deltas.length,
        fpsMean: +((deltas.length / total) * 1000).toFixed(1),
        fpsMin: +(1000 / sorted[sorted.length - 1]).toFixed(1),
        frameTimeP95Ms: +pct(0.95).toFixed(1),
        pctFramesOver33ms: +((deltas.filter((d) => d > 33.4).length / deltas.length) * 100).toFixed(1),
      };
      console.table(row);
      resolve(row);
    };
    requestAnimationFrame(tick);
  });
```

Ele mede o intervalo entre quadros do navegador. Para comparar resultados, repita o mesmo gesto de câmera em todas as rodadas e deixe o contador de FPS da tela **desligado**, porque ele também consome processamento.

> [!TIP]
> O contador mostra só os quadros por segundo. Para ver o número de chamadas de desenho e de triângulos de um quadro, é preciso ler `renderer.info` no código do mapa durante o desenvolvimento.

## Peso dos modelos 3D

O mapa baixa todos os modelos ao ser aberto, e o sistema **não otimiza nem comprime** os arquivos `.glb`: a otimização é manual, antes do envio. Veja o guia "Cadastrando um modelo 3D no mapa". Duas coisas pesam:
- **Tamanho do arquivo:** afeta o tempo de carregamento, principalmente em conexões lentas;
- **Cópias de um mesmo modelo:** o arquivo é baixado uma vez, mas cada cópia na cena soma uma chamada de desenho.

## Limitações conhecidas

- **Compressão e otimização dos `.glb` não são automáticas.** Há espaço para uma etapa de otimização no envio (compressão de geometria e de texturas, instanciação de cópias).
- **Os `.glb` não recebem cabeçalhos de cache de longa duração.** O *hook* `static_cache_headers.pb.js` trata apenas os arquivos de `/assets/*` e manda `no-cache` no restante, e ignora os caminhos de `/api/`, onde ficam os arquivos enviados. Cada visita pode baixar os modelos de novo.
