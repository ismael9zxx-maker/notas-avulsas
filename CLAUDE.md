# Notas Avulsas: guia de manutenção

App para controlar as notas avulsas entregues pela expedição a quem recebe as notas,
e as devoluções. O usuário fala português: responda em português, com passos simples.

> Este repositório é **público** (GitHub Pages). Nunca grave aqui e-mail, senha,
> hash de senha, ID da planilha nem outros dados pessoais.

## Como o app é montado

Há duas partes, e só a primeira está neste repositório:

1. **Casca (este repo, publicada no GitHub Pages)**
   - `index.html`: abre o app do Apps Script num `<iframe>` (constante `APP_URL`, o link `/exec`
     da implantação). Também mostra a tela "Carregando" e o aviso "Sem internet".
   - `sw.js`: service worker que guarda só a casca em cache (rede primeiro). Os dados sempre vêm da internet.
   - `manifest.webmanifest` e os ícones: instalação como app no celular (PWA).
   - Site: https://ismael9zxx-maker.github.io/notas-avulsas/

2. **App de verdade (Google Apps Script, fora do repo)**
   - Projeto de Apps Script **vinculado à planilha Google "Notas Avulsas"** (no Drive do dono).
     Para abrir: planilha → **Extensões → Apps Script**.
   - `Código.gs` (servidor) + HTML do app. O código **não está neste repo**.
   - Implantação de app da Web: **Executar como: eu (dono)** · **Quem pode acessar: qualquer pessoa**.
   - Planilha:
     - aba **Notas**: uma linha por nota (ID, nº do pedido, cliente, status, quem lançou/recebeu, devoluções…).
     - aba **Usuarios**: Usuário · Senha (hash) · Perfil · Foto (link).
       Perfis: `admin` (recebe as notas: "Confirmar recebimento") e `expedicao` (lança as notas).
   - Funções que o HTML chama via `google.script.run`: `getUsuarios`, `entrar`, `criarSenha`, `getDados`,
     `confirmarRecebimento`, `apagarNota`, `desfazerDevolucao`, `desfazerVolta`, `confirmarVolta`, `rebaixarNota`, etc.

## Onde está o erro?

- Mensagem começando com **`Exception:`** → vem do `Código.gs` (servidor), não deste repo.
- Tela branca, não carrega, ícone/instalação → olhar `index.html`, `sw.js` e o manifesto.
- Lista de usuários errada ou alguém não consegue receber → conferir o **Perfil** na aba Usuarios.

## Problemas já resolvidos

### "Exception: Você não tem permissão para acessar o documento solicitado" (18/12/2026)
- Sintoma: as notas apareciam, mas **Confirmar recebimento** falhava para todos os usuários.
- Causa: a autorização do Apps Script (conta do dono) deixou de valer para gravar na planilha.
- Solução (feita pelo dono, no computador):
  1. Planilha → Extensões → Apps Script.
  2. Escolher uma função (ex.: `getUsuarios`) → **Executar** → entrar com a conta do dono → *Avançado → Acessar* → **Permitir**.
  3. **Implantar → Gerenciar implantações → lápis → Versão: Nova versão → Implantar**
     (editar a implantação existente mantém o mesmo link `/exec`; não precisa mudar o `index.html`).
  4. Fechar e abrir o app no celular e testar.

## Como trabalhar no Apps Script a partir do computador

Recomendado: **clasp** (CLI oficial do Google):
1. Ligar a API do Apps Script em https://script.google.com/home/usersettings (o dono faz).
2. `npm install -g @google/clasp` e `clasp login` (o dono aprova no navegador).
3. Pegar o ID do script em Apps Script → ⚙️ Configurações do projeto, e rodar `clasp clone <ID>`
   numa pasta **fora deste repo** (ou numa pasta ignorada pelo git), porque o código pode conter dados privados.
4. Editar → `clasp push` → publicar nova versão com `clasp deploy -i <ID da implantação>`
   (mesmo ID da implantação atual, para o link `/exec` não mudar).

Telas de permissão do Google só o dono pode aprovar.

## Ambiente de nuvem

Nas sessões do Claude Code na nuvem, use o ambiente **notas-avulsas**: ele libera o acesso a
`script.google.com`, para abrir e testar o app.
