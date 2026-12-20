# Hub de Estudos — IME-USP

Hub de estudos pessoal em um único arquivo (`index.html`), 100% offline, sem dependências externas.
Módulos: Exatas e Naturezas, Caderno de Repertórios, Corretor de Redações, Corretor de Discursivas, Caderno de Erros e Flashcards.

## Como publicar no GitHub Pages

### Opção A: pelo site do GitHub (sem instalar nada)
1. Em github.com, clique em **New repository**. Dê um nome (por exemplo `hub-estudos`) e crie o repositório como **Public**.
2. Na página do repositório, clique em **uploading an existing file** (ou **Add file → Upload files**).
3. Envie todos os arquivos desta pasta: `index.html`, `README.md`, `.nojekyll` e `.gitignore`. Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main** e pasta **/ (root)**. Clique em **Save**.
5. Aguarde 1 a 2 minutos. O endereço ficará assim: `https://SEU-USUARIO.github.io/hub-estudos/`

### Opção B: pelo terminal (git)
```bash
cd hub-estudos
git init
git add .
git commit -m "Hub de Estudos"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/hub-estudos.git
git push -u origin main
```
Depois, ative o Pages como nos passos 4 e 5 acima.

## Seus dados e o backup
Os dados ficam no `localStorage` do navegador, separados por endereço. Ao abrir o Hub no endereço novo do GitHub Pages, ele começa vazio.
Para levar seus dados do endereço antigo:
1. No endereço antigo, na barra lateral, clique em **Exportar JSON**.
2. No endereço novo, clique em **Importar JSON** e escolha **Mesclar** ou **Substituir**.

Faça um backup de tempos em tempos: limpar os dados do navegador apaga o conteúdo salvo.

## Atualizar o site
Para trocar a versão, substitua o `index.html` no repositório (upload ou `git push`). O Pages republica sozinho.

## Ícone do app (tela de início do iPhone/iPad)
Os arquivos `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `favicon-32.png` e `manifest.webmanifest` precisam ficar na **mesma pasta do `index.html`** (raiz do repositório).
Se você já tinha adicionado o atalho antes, remova-o da tela de início e adicione de novo pelo Safari (Compartilhar → Adicionar à Tela de Início): o iOS só lê o ícone na hora de adicionar.
