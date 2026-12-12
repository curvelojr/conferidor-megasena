# 🍀 Conferidor Mega-Sena IA

Aplicativo web responsivo (PWA) que utiliza visão computacional (Gemini API) para ler fotos de bilhetes físicos da Mega-Sena e comparar automaticamente todos os jogos com o resultado oficial.

## Estrutura do Projeto

```text
conferidor-megasena/
├── index.html          # App completo (PWA, câmera, leitura por IA e conferência)
├── manifest.json       # Permite instalar o app na tela inicial do Android/iOS
├── api/
│   └── analyze.js      # Endpoint serverless (Vercel) para proteger a API Key
├── .gitignore          # Evita subir arquivos locais ou chaves (.env)
└── README.md           # Instruções de instalação e deploy
```

## Como publicar gratuitamente

### Opção A: Vercel (Recomendado — Chave API oculta no servidor)
1. Gere uma chave gratuita em [Google AI Studio](https://aistudio.google.com/apikey).
2. Suba este repositório para o seu GitHub.
3. Acesse [vercel.com](https://vercel.com), clique em **Add New Project** e importe o repositório.
4. Em **Environment Variables**, adicione:
   - Nome: `GEMINI_API_KEY`
   - Valor: `sua_chave_aqui`
5. Clique em **Deploy**.

### Opção B: GitHub Pages (100% Estático)
1. No repositório do GitHub, vá em **Settings → Pages**.
2. Em **Branch**, selecione `main` e clique em **Save**.
3. Abra o link gerado no celular, toque no ícone **⚙️** no topo e cole sua chave do Google AI Studio (ela fica salva apenas no seu navegador).
