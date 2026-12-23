# Gerador de Lettering

Cria letterings animados (nome, descrição, CRM e RQE) e exporta em MOV com transparência, sequência PNG ou PNG do quadro. Tudo roda no navegador.

## Como usar

1. Escolha a cor no topo: roxo, azul, vermelho ou amarelo. Outras cores ficam no painel **Cores**.
2. Preencha nome, descrição e CRM.
3. Escolha a resolução e exporte.

## Banco de letterings

**Neste navegador (sem configurar nada).** **Salvar no banco** guarda o lettering neste navegador. Limpar os dados do navegador apaga esses letterings.

**No GitHub (para todos).** O banco compartilhado é o arquivo `dados/letterings.json`. Quem abre o site vê a lista; para gravar:

1. No GitHub, abra **Settings › Developer settings › Fine-grained tokens** e crie uma chave com acesso só a este repositório e a permissão **Contents: Read and write**.
2. No gerador, abra **Conectar ao GitHub**, confira o repositório e a branch, cole a chave e conecte.

Cada mudança vira um commit. A chave fica só no navegador de quem conectou: nunca a coloque nos arquivos do site. Se o repositório for público, os nomes e números de CRM salvos nele também são.

**Um banco para várias ferramentas.** Preencha `"repo"` (`usuario/repositorio`, público) e `"branch"` em `dados/config.json`, com o mesmo valor aqui e no editor de cortes.

## Colocar a sua identidade

- **Nome e ícones:** `index.html` e a pasta `assets/`.
- **Cores da interface:** `tema/tokens.css`.
- **Cores prontas do lettering:** `BRANDS`, em `script.js`.

## Publicar no GitHub Pages

Em **Settings › Pages**, escolha **Deploy from a branch**, a branch publicada e a pasta `/ (root)`. Não há build nem dependências para instalar. Contas gratuitas do GitHub só publicam o Pages de repositórios públicos.

Para testar no computador, rode `python -m http.server` nesta pasta e abra `http://localhost:8000`. Com duplo clique no arquivo, o navegador bloqueia a leitura dos dados.
