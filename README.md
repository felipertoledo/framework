# Consultório do Vovô — Portfólio clínico

Site-portfólio do **Framework Felipe Toledo**: um copiloto clínico de Medicina
de Família e Comunidade para o Claude, acompanhado do **Consultório do Vovô**,
prontuário eletrônico local-first com criptografia de ponta a ponta.

**Felipe Ribeiro Toledo — Médico de Família e Comunidade — CRM-SP 216.986**
USF 5 "José Pascoal Rosolim" — Estiva Gerbi/SP

---

## O que tem aqui

- **O framework** (protagonista) — as quatro lentes, o Plano Terapêutico
  Singular, a Prevenção Quaternária e a trava antifabricação de citações.
- **Um caso real** conduzido de ponta a ponta com o framework (anonimizado):
  a entrada bruta da teleconsulta, o raciocínio devolvido e os dois documentos
  gerados (relatório de co-manejo e devolutiva ao paciente).
- **Como usar** o framework no seu próprio Claude, com os 9 arquivos `.md`
  prontos para baixar.

## Publicar no GitHub Pages

Suba estes arquivos para o repositório e ative o GitHub Pages (branch `main`,
pasta raiz):

```
index.html                 ← a página (tudo embutido: fontes, estilos, scripts)
assets/framework/*.md      ← os 9 módulos do framework (downloads)
assets/docs/*.pdf          ← os PDFs do caso real (downloads)
```

`index.html` é autossuficiente. A pasta `assets/` precisa subir junto porque
os arquivos `.md` e `.pdf` são oferecidos como download na página.

## Como usar o framework no Claude

1. Baixe os 9 arquivos de `assets/framework/`.
2. Crie um **Projeto** em claude.ai.
3. Adicione os 9 `.md` ao **Conhecimento** do Projeto.
4. Na conversa, mande apenas **`ubs`** — o consultório abre.
5. Use sempre o **modelo mais recente do Claude**, com **raciocínio estendido
   no esforço máximo**.

## Avisos

Ferramenta de apoio à decisão — não substitui o julgamento clínico nem o exame
do paciente. O caso é anonimizado e as hipóteses não constituem diagnóstico
fechado. Em sofrimento intenso ou risco: **CVV 188** (24h).

## Licença

Código sob **MIT**. Conteúdo clínico e documentos sob **CC BY-SA 4.0**.

---

*O app Consultório do Vovô: <https://felipertoledo.github.io/Consultoriodovovo/>*
