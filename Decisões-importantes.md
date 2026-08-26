# Funcionalidade de drag-and-drop

A função de **DND** - _drag-and-drop_ (arraste-e-solte) - da aplicação é usada principalmente para criar e gerenciar blocos de conteúdo em uma página. Para implementar essa utilidade sem adicionar uma dependência extra ao projeto, a API nativa de **DND** do navegador é usada. Dentre os motivos da escolha, figuram:
- Baixo custo de manutenção;
- Controle total;
- Reduz a carga de manutenção;
- Cabe dentro das nossas necessidades atuais.