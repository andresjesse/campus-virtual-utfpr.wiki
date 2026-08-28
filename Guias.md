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