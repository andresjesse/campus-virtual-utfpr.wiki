# Iniciando o projeto

Acesse o guia dentro do tópico [iniciando](https://github.com/andresjesse/campus-virtual-utfpr/wiki/Come%C3%A7ando) para ter mais detalhes sobre como customizar, configurar e iniciar a aplicação.

# Adicionando novos tipos de blocos de conteúdo

A aplicação usa valores centralizados e derivações para criar tipos e enumerações dinâmicas que são consumidas dentro do projeto. Um bom exemplo é, justamente, os blocos de conteúdo. Em `src/constants/content-constants`, existe a constante `PAGE_BLOCKS_COLLECTIONS`. Essa constante é usada para criar dinamicamente a enumeração `ContentPageBlocksEnum` e, em seguida, o tipo `ContentPageBlockType`. Esses instrumentos são utilizados para ajudar a tipar o uso referente aos blocos de conteúdo atráves do código.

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