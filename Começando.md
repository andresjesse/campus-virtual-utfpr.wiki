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

