# Iniciando o projeto

Acesse o guia dentro do tópico [iniciando](https://github.com/andresjesse/campus-virtual-utfpr/wiki/Come%C3%A7ando) para ter mais detalhes sobre como customizar, configurar e iniciar a aplicação.

# Adicionando novos tipos de blocos de conteúdo

Para adicionar novos blocos, você precisa modificar dois lugares:
1. A constante que define quais os tipos disponíveis (que usam o mesmo nome da coleção no PB).
2. Os registros que mapeiam cada tipo de block para o seu respectivo componente em cada contexto.

Veja abaixo.

## Fonte única de verdade

A aplicação usa valores centralizados e derivações para criar tipos e enumerações dinâmicas que são consumidas dentro do projeto. Um bom exemplo é, justamente, os blocos de conteúdo. Em `src/constants/content-constants`, existe a constante `PAGE_BLOCKS_COLLECTIONS`. Essa constante é usada para criar dinamicamente a enumeração `ContentPageBlocksEnum` e, em seguida, o tipo `ContentPageBlockType`. Esses instrumentos são utilizados para ajudar a tipar o uso referente aos blocos de conteúdo atráves do código.

## Tipos e enumarações customizadas

Exemplo do uso da enumeração, em `content-page-service.ts`:
```typescript
export async function getRtfBlocksMetadata(
  pageId: string,
  withTimestamps: boolean
): Promise<ContentPageBlockMetadata[]> {
  return await pocketbase
    .collection(ContentPageBlocksEnum.RTF_BLOCK).getFullList<ContentPageBlockMetadata>({
      filter: `page="${pageId}"`,
      fields: `id,title,collectionName${withTimestamps ? `,created,updated` : ''}`,
      requestKey: null
    })
}
```

Exemplo do uso do tipo, em `BlockDisplayHeader.tsx`:
```typescript
type RtfBlockDisplayHeaderProps = {
  metadata: ContentPageBlockMetadata
  onDelete: () => Promise<void>
  onEdit: (blockId: string, collectionName: ContentPageBlockType) => void
}
```

O `ContentPageBlockType` é usado para delimitar quais nomes de coleções estão disponíveis.

## Componentes customizados

Os componentes são selecionados dinamicamente a partir de um registro que usa `ContentPageBlockType` e `ContentPageBlocksEnum` para gerar um componente maleável. Por exemplo, para renderizar os componentes de _preview_ na lista de blocos, o registro mapeia cada tipo para um componente diferente em `frontend/src/components/content-input/content-blocks/registry.ts`:
```ts
export const BLOCK_DISPLAY_BODY: Record<ContentPageBlockType, ComponentType<BlockDisplayBodyProps>> = {
  [ContentPageBlocksEnum.RTF_BLOCK]: RtfBlockDisplayBody,
  [ContentPageBlocksEnum.FILE_BLOCK]: ImageBlockDisplayBody,
  [ContentPageBlocksEnum.DIAGRAM_BLOCK]: DiagramBlockDisplayBody
}
```

# Cadastrando um modelo 3D no mapa

Para um elemento do campus aparecer no mapa interativo, são necessárias três coisas: o **arquivo do modelo** (`.glb`), uma **entidade 3D** que o posiciona na cena e, se o elemento deve ser clicável, uma **página de conteúdo** vinculada a ela.

## 1. Preparando o modelo no Blender

O projeto aceita apenas arquivos `.glb` (glTF binário, tipo `model/gltf-binary`), com no máximo **5 MB** cada. Esse limite é o padrão do PocketBase para campos de arquivo e foi mantido sem nenhum estudo de desempenho por trás; é um teto técnico, não um tamanho recomendado.

> [!WARNING]
> Mesmo abaixo do limite, **mantenha cada arquivo o mais enxuto possível**. O mapa baixa todos os modelos ao ser aberto, e arquivos pesados prejudicam principalmente quem usa conexões lentas ou limitadas (como dados móveis).

> [!IMPORTANT]
> O sistema **não otimiza nem comprime** os arquivos: o `.glb` enviado é exatamente o que será baixado pelos visitantes. A otimização é manual e deve ser feita antes do envio.

Recomendações:
- **Poucos polígonos.** A capacidade do mapa rodar em celulares simples é um objetivo permanente, então modelos leves são essenciais.
- **Texturas pequenas ou nenhuma.** Texturas embutidas costumam dominar o tamanho do arquivo.
- **Nada de compressão Draco, Meshopt ou KTX2.** O carregador do mapa (`GLTFLoader`) não está configurado com os decodificadores correspondentes; um arquivo comprimido desse jeito não carregaria.
- Exporte em *File > Export > glTF 2.0*, formato **glTF Binary (.glb)**.

> [!TIP]
> Um modelo repetido (postes, árvores) deve ser **um único mesh** usado por várias entidades. Ele é baixado uma vez, mas cada cópia desenhada soma uma chamada de desenho, o que pesa em aparelhos fracos.

## 2. Cadastrando o mesh

No painel administrativo, abra **Arquivos Mesh** e clique em **Novo Mesh**:

| Campo | Regra |
|---|---|
| Identificador | Letras minúsculas, números e underscores, sem espaços. Deve ser **único** |
| Descrição | Opcional |
| Arquivo GLB | Arraste o `.glb` ou use o botão de seleção |

Para trocar o arquivo de um mesh existente, edite-o e use **Substituir arquivo**.

> [!WARNING]
> Excluir um mesh afeta todas as entidades 3D que o usam.

## 3. Criando a entidade 3D

Em **Entidades 3D**, crie uma **Nova Entidade 3D**:

| Campo | Regra |
|---|---|
| Slug | Letras minúsculas, números, hífen e underscore, começando e terminando com letra ou número. Deve ser **único**; ele identifica a entidade nas rotas do mapa |
| Mesh | O mesh cadastrado no passo anterior |
| Ativo | Só entidades ativas aparecem no mapa |
| Posição, Rotação e Escala | Valores por eixo (X, Y e Z) |

## 4. Tornando a entidade clicável

Só entidades que têm uma **página de conteúdo** vinculada podem receber destaque ao passar o mouse e abrir o painel ao clicar. Entidades sem página (o terreno, árvores, postes) aparecem na cena, mas servem apenas de cenário. Uma página sem blocos já conta como vinculada.

## 5. Conferindo o resultado

Abra o mapa e confira se o elemento aparece na posição certa e se o destaque funciona. Se o desempenho piorar em celulares, use a opção de mostrar FPS do menu de configurações gráficas e compare antes e depois de incluir o modelo.
