# Preparações para iniciar o projeto

> [!IMPORTANT]
> Os comandos executados neste documento tem por referencia sistemas operacionais baseados em Linux.

## Requisitos
- Docker

## Primeiros passos

### Clonando o projeto

Clone o projeto para uma pasta local.

### Preenchendo o arquivo `.env`

Uma cópia do arquivo `.env` está localizada dentro do diretório `/frontend`. Para criar uma cópia para o seu projeto, execute (dentro da pasta mencionada):
```
cp .env.example .env
```

Em seguida, altere os dados conforme necessidade.

> [!TIP]
> Existe um aviso dentro de `.env.example` para manter os dados do `.env` sincronizados com `src/config/branding.ts`. Isso é importante para manter as configurações da aplicação que tangenciam a interface de usuários sempre corretas e atualizadas.

### O que não vai no git

Alguns arquivos necessários para rodar o projeto ficam **fora do versionamento**:

| Arquivo ou pasta | O que contém | Se faltar |
|---|---|---|
| `frontend/.env` | Variáveis de marca e a URL do backend | O `index.html` mostra avisos como `%VITE_BRAND_FAVICON% is not defined` e o app aponta para o backend errado |
| `backend/pb_data/` | Banco de dados e arquivos enviados (modelos `.glb`, imagens, vídeos) | O banco nasce vazio: o mapa abre sem entidades e o PocketBase pede a criação de um superusuário |

Isso vale também para quem usa `git worktree` ou um segundo clone: cada cópia começa **sem** esses itens. Para reaproveitar os dados de outra cópia, pare o backend dela e copie a pasta `backend/pb_data/` inteira (banco e `storage/`) para a nova, e faça o mesmo com o `.env`.

> [!WARNING]
> Copiar `pb_data` com o backend em execução pode corromper o banco, que usa arquivos auxiliares (`-wal` e `-shm`). Pare o contêiner antes.

### Alterando configurações operacionais e de estilo (opcional)

As configurações operacionais e de estilo da aplicação se encontram em `src/config/branding.ts`. Para alterá-las, basta modificar os dados dentro deste arquivo. Esse arquivo reúne tanto elementos que ditam características visuais (como paletas de cores) como variáveis operacionais, como o _namespace_ do local storage.

> [!NOTE]
> Os dados do arquivo `.env` dizem respeito aos metadados e outras informações de "alto nível" dentro da página web. O arquivo de estilos apresenta configurações que alteram os componentes e o tema padrão do Mantine (biblioteca de UI adotado no projeto).

# Subindo a aplicação

Com as configurações preliminares ajustadas, é hora de subir a aplicação. Para isso, execute:

```
docker compose up
```

Este comando:
- Levanta os contêineres do back e frontend;
- Aplica os snapshots e migrations;
- Expõe o frontend na porta `3000` e o backend nas portas `8080` e `8090`;

Com a aplicação de pé, o pocketbase exige um superusuário para que o backend seja gerenciado. Existem duas alternativas para criar este usuário especial.

## Criando o superusuário do PocketBase

### Via CLI

É possível executar um comando para criar o usuário diretamente no contêiner do backend:
```
docker exec -it backend /pb/pocketbase superuser upsert $EMAIL $SENHA
```

### Via UI do pocketbase no navegador

Também existe a possibilidade de realizar a criação pela UI do próprio pocketbase ao acessar o link disponibilizado quando o sistema é iniciado e ainda não existe um superusuário:

<img width="900" alt="image" src="https://github.com/user-attachments/assets/d9d6b403-d5e1-4b87-84c2-b362b37258e7" />

## Migrations

As _snapshots_ do banco de dados são aplicados automaticamente assim que o sistema é iniciado.
Caso isto não ocorra, entre no contêiner do backend, navegue até a pasta `/pb` e execute o 
seguinte comando:

```bash
./pocketbase migrate up
```

## Acessando o painel de gerenciamento do PocketBase

O painel de gerenciamento fica em:
`http://0.0.0.0:8080/_/`

## Armadilhas do ambiente local

### O mapa abre vazio depois de um `yarn build`

O arquivo `frontend/.env.production` define `VITE_POCKETBASE_URL=/`, que é o valor usado no deploy (o backend responde na mesma origem, atrás do proxy). O `vite build` lê esse arquivo e ele **sobrescreve** o seu `.env`. Servir esse build localmente (por exemplo, com `yarn preview`) faz o app pedir os dados à própria porta do frontend, e o mapa vem sem entidades.

Para testar localmente uma versão compilada, use o modo de desenvolvimento, que lê o `.env`:

```bash
yarn build --mode development && yarn preview
```

O `docker compose up` (servidor de desenvolvimento) não tem esse problema.

### Arquivos criados como root

Os contêineres rodam como `root`. Por isso, pastas como `frontend/node_modules` e `backend/pb_data` podem ficar com dono `root` no seu computador, e comandos como `yarn build` ou `yarn test` falham com `EACCES: permission denied`. Para devolver a posse a você, a partir da pasta do projeto:

```bash
docker run --rm -v "$PWD/frontend:/f" node:lts-alpine3.22 chown -R $(id -u):$(id -g) /f/node_modules
```

(Para `backend/pb_data`, troque o volume para `"$PWD/backend:/b"` e o caminho para `/b/pb_data`.)

> [!NOTE]
> Se você apagar o `node_modules` de um `git worktree` e ele for um link simbólico para outra cópia do projeto, o contêiner não o enxerga e o `yarn` falha com `EEXIST: file already exists, mkdir '/app/node_modules'`. Use uma pasta real.

### Acessando de outro aparelho (celular, tablet)

O `.env` precisa usar o endereço do computador na rede (por exemplo, `VITE_POCKETBASE_URL=http://192.168.0.10:8080`), não `localhost`, senão o aparelho tenta falar com ele mesmo. O computador e o aparelho precisam estar na mesma rede, e as portas `3000` e `8080` precisam estar liberadas no firewall.

> [!TIP]
> Recursos do navegador que exigem contexto seguro (como a leitura de memória do aparelho, usada para escolher o perfil gráfico) só funcionam em HTTPS ou `localhost`. Com acesso por IP em HTTP eles retornam vazio.
