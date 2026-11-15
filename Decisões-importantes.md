# Funcionalidade de drag-and-drop

A função de **DND** - _drag-and-drop_ (arraste-e-solte) - da aplicação é usada principalmente para criar e gerenciar blocos de conteúdo em uma página. Para implementar essa utilidade sem adicionar uma dependência extra ao projeto, a API nativa de **DND** do navegador é usada. Dentre os motivos da escolha, figuram:
- Baixo custo de manutenção;
- Controle total;
- Reduz a carga de manutenção;
- Cabe dentro das nossas necessidades atuais.

<!--
RASCUNHO das adições à página "Decisões importantes" da wiki (não publicado).
Onde entra: depois de "Funcionalidade de drag-and-drop" (mesmo formato: título, explicação e lista de motivos).
Conferido no código (branch development): Three.js direto e ciclo de vida no hook, barramento de eventos
(ENTITY_SELECTED / SELECTION_CLEARED), tour próprio (VirtualMapTour, Mask e Card; sem biblioteca no package.json),
sombras com autoUpdate desligado e needsUpdate após o carregamento, detecção do perfil gráfico.
A CONFIRMAR com você: os motivos de cada decisão (marcados abaixo) são deduzidos do código e da conversa.
-->

# Mapa interativo com Three.js direto (sem React Three Fiber)

O mapa é construído diretamente com a biblioteca **Three.js**, sem uma camada de integração com o React, como o React Three Fiber. Todo o ciclo de vida da cena (renderizador, câmera, luzes, controles, laço de renderização e liberação de recursos) fica concentrado em um único `useEffect`, no hook `use-virtual-map`. Dentre os motivos da escolha, figuram:
- Os objetos da cena **nunca ficam no estado do React**, o que evita renderizações desnecessárias da interface;
- Controle total sobre o laço de renderização e a liberação de memória da GPU;
- Uma dependência a menos, com menos risco de incompatibilidade com novas versões do React;
- O Three.js é carregado só quando o mapa é aberto (`lazy`), mantendo-o fora do pacote principal.

> [!WARNING]
> Por causa disso, qualquer objeto adicionado à cena deve ser alcançável a partir dela, para ser liberado na desmontagem. Veja "Armadilhas do mapa interativo".

# Comunicação entre o mapa e a interface por barramento de eventos próprio

O mapa e a interface (painel de detalhes, menu, destaque) conversam por um **barramento de eventos** próprio (`virtualMapEventBus`), com eventos como `ENTITY_SELECTED` e `SELECTION_CLEARED`. Dentre os motivos da escolha, figuram:
- Mantém o mapa desacoplado do estado do React, coerente com a decisão anterior;
- Evita uma biblioteca de gerenciamento de estado para um caso de uso pequeno;
- Simples de testar: os componentes publicam e assinam eventos tipados.

# Tour de apresentação sem biblioteca externa

O tour guiado de primeira visita foi implementado com componentes próprios (`VirtualMapTour`, com máscara de destaque e cartão de texto), em vez de uma biblioteca de tours. Dentre os motivos da escolha, figuram:
- Evita mais uma dependência, com os riscos de manutenção e de compatibilidade com o React;
- Controle sobre o conteúdo e o fluxo, incluindo etapas específicas do projeto (como a de configurações gráficas) e o adiamento do tour quando o visitante abre um link direto para uma entidade;
- Textos centralizados em `messages.json`, como o resto da aplicação.
<!-- CONFIRMAR: estes motivos são deduzidos; ajuste se houver outros (ex.: peso no pacote, API da biblioteca). -->

# Sombras estáticas por padrão

As sombras são calculadas **uma vez**, depois que os modelos carregam, e não a cada quadro (`shadowMap.autoUpdate` desligado). Os testes de desempenho em aparelhos de menor capacidade mostraram que o cálculo contínuo das sombras era um dos principais custos por quadro, e o campus, por ser estático, não perde qualidade visível com essa mudança. O visitante pode desligar as sombras no menu de configurações gráficas.

> [!NOTE]
> Mover uma entidade depois do carregamento não atualiza a sombra, porque ela só é recalculada quando a cena é montada.

# Perfil gráfico escolhido automaticamente, com ajuste manual

O mapa escolhe a **densidade de pixels** ao iniciar, a partir de sinais do aparelho:
- poucos núcleos ou pouca memória: densidade **baixa**;
- tela de toque: densidade **média**;
- demais casos: densidade **alta**.

O visitante pode mudar esse perfil, desligar as sombras e mostrar o contador de FPS pelo menu de configurações gráficas, e a escolha é salva no navegador (*local storage*). Dentre os motivos da escolha, figuram:
- Aparelhos simples ganham desempenho sem que o visitante precise configurar nada;
- Aparelhos potentes mantêm a qualidade máxima;
- A heurística é simples e barata, sem testes de desempenho na abertura.

> [!WARNING]
> A detecção tem limites. `deviceMemory` só existe em contexto seguro (HTTPS ou `localhost`) e vem arredondado, e aparelhos de desempenho muito diferente podem ter os mesmos núcleos e memória. Por isso o ajuste manual existe.
