# NEXTEL SECURE PTT - PWA

Versão simples, potente e com feeling do rádio Nextel clássico.

## Características

- Botão PTT amarelo grande (estilo Nextel clássico)
- Chirp real de início e finalização (Web Audio API)
- Interface limpa e fácil de usar
- Gravação de voz funcional
- Troca de canais
- Suporte a teclado (barra de espaço)
- Totalmente funcional como PWA

## Como usar localmente

```bash
# Entre na pasta
cd nextel-ptt-pwa-final

# Rode com HTTPS (obrigatório para microfone)
npx serve . --ssl
```

Acesse: `https://localhost:3000`

## Deploy em Produção (Recomendado)

### Vercel (Mais fácil)

```bash
npm install -g vercel
vercel
```

Ou arraste a pasta para [vercel.com](https://vercel.com)

### Netlify

Arraste a pasta para [netlify.com](https://netlify.com)

Ambos dão HTTPS automático e domínio grátis.

## Estrutura

```
nextel-ptt-pwa-final/
├── index.html      ← Código principal (simples e poderoso)
├── manifest.json   ← Configuração PWA
└── README.md       ← Este arquivo
```

## Notas

- O chirp é gerado via Web Audio API (não precisa de arquivos de áudio)
- Para produção real, recomenda-se implementar backend + criptografia verdadeira
- Este é um protótipo funcional e bonito

---

**Pronto para usar. Simples. Potente. Com alma de Nextel.**
