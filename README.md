# Controle de Desconto 15% — OMNI

Sistema web estático (sem back-end) para atendentes consultarem o código de um
cliente e registrarem o uso do desconto de 15%. Roda direto no navegador, tanto
aberto localmente quanto publicado no GitHub Pages.

## Funcionalidades

- Busca por **código exato** ou por **parte do nome** (ignora acentos).
- Exibe a ficha do cliente e o **status do desconto**: `DISPONÍVEL` ou `JÁ UTILIZADO` (com data/hora).
- Botão para **marcar** o uso do desconto, com confirmação e trava contra duplicidade.
- **Estorno** para corrigir marcações feitas por engano.
- Painel de **descontos utilizados** com **exportação CSV** e **backup/restauração (.json)**.

## Estrutura

```
desconto-omni/
├── index.html          # página
├── assets/
│   ├── style.css       # estilos
│   └── app.js          # lógica (busca, marcação, persistência)
├── data/
│   └── clientes.js     # base de clientes (gerada da planilha)
├── README.md
├── LICENSE
└── .gitignore
```

## Como rodar localmente

Abra o `index.html` no navegador (duplo clique). Não precisa de servidor.

## Publicar no GitHub Pages

1. Crie um repositório e envie os arquivos:
   ```bash
   git init
   git add .
   git commit -m "Sistema de controle de desconto 15%"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
   git push -u origin main
   ```
2. No GitHub: **Settings → Pages → Source: `main` / `/ (root)`** e salve.
3. Em ~1 minuto o site fica disponível em `https://SEU_USUARIO.github.io/SEU_REPO/`.

## Como os dados são guardados (importante)

O status dos descontos é salvo no **LocalStorage do navegador**. Isso significa:

- Os dados **persistem** entre fechamentos do navegador, no **mesmo dispositivo e navegador**.
- Os dados **não são compartilhados** entre máquinas/navegadores diferentes. Cada
  atendente em outro computador terá sua própria contagem.
- Para transportar registros entre máquinas, use **Backup .json** (exportar) e
  **Restaurar** (importar) no painel "Ver descontos utilizados".

Se vários atendentes precisarem ver **o mesmo controle em tempo real**, é necessário
um armazenamento compartilhado (um back-end leve, ex.: Supabase, Firebase ou uma
planilha integrada). O GitHub Pages sozinho não oferece isso por ser hospedagem estática.

## ⚠️ Privacidade dos dados (LGPD)

O arquivo `data/clientes.js` contém nomes, endereços e telefones de clientes reais.
**Não publique este repositório como público.** Use um **repositório privado**.
Lembre-se de que o GitHub Pages de um repositório público expõe todos os arquivos —
inclusive a base de clientes. Para Pages em repositório privado é necessário um plano
pago do GitHub, ou hospede em ambiente de acesso restrito.

## Atualizar a base de clientes

Regenere o `data/clientes.js` a partir da planilha. O conteúdo deve ficar assim:

```js
window.CLIENTES = [
  { "cod": "5076", "nome": "M S C HOLDING LTDA", "rua": "...", "bairro": "...",
    "cidade": "MANAUS", "uf": "AM", "contato": "(92) 3306-4100", "compra": "" },
  // ...
];
```
