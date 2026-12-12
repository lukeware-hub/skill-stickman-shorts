# skill-stickman-shorts

[English](README.md) | Português

Um plugin do Claude Code com uma skill, `stickman-shorts`.

Ensina o método para fazer um short animado de história sem rosto (boneco de palito ou personagens 2D): história, elenco consistente, clipes curtos encadeados pelo último quadro, narração expressiva, música calma, edição, miniatura, títulos e o aviso de conteúdo de IA. A tecnologia é escolhida com você na hora de rodar.

## O que o agente aprende

Depois desta skill o agente sabe guiar você de uma página vazia até um short animado de história sem rosto (boneco de palito ou personagens 2D simples) pronto. O método, em etapas neutras de tecnologia:

1. Briefing: duração, idioma, formato, tema.
2. Ideias e história: dez ideias, uma escolhida, com escalada e reviravolta.
3. Elenco e referências consistentes dos personagens.
4. Cena dividida em clipes curtos, cada um começando no último quadro do anterior.
5. Roteiro de narração sem marcas de tempo e voz expressiva.
6. Música de fundo calma que não assusta.
7. Edição com sincronia, legendas e níveis.
8. Miniatura, títulos e descrição.
9. Arquivo do pacote e o aviso de conteúdo de IA.

As ferramentas não fazem parte da skill: na hora de rodar ela lista o que cada etapa precisa, detecta o que você tem e pede que você escolha.

## Vídeos de origem

Esta skill foi aprendida de:


Método resumido com palavras próprias; os vídeos pertencem aos seus autores.

## Requisitos

- [Claude Code](https://docs.claude.com/en/docs/claude-code) ou Claude Cowork (o app desktop do Claude)

## Instalação

**Opção A: dentro do Claude Code** (digite na caixa de conversa):

```
/plugin marketplace add lukeware-hub/skill-stickman-shorts
/plugin install skill-stickman-shorts@skill-stickman-shorts
```

**Opção B: pelo terminal:**

```
claude plugin marketplace add lukeware-hub/skill-stickman-shorts
claude plugin install skill-stickman-shorts@skill-stickman-shorts
```

**Opção C: peça ao Claude.** Diga: "instale o plugin skill-stickman-shorts do marketplace lukeware-hub/skill-stickman-shorts".
O Claude roda os comandos da opção B.

**Opção D: app desktop do Claude / Cowork.** Nas configurações de plugins do app, adicione o marketplace `lukeware-hub/skill-stickman-shorts` e instale `skill-stickman-shorts`, ou peça ao Claude lá: "instale o plugin skill-stickman-shorts do marketplace lukeware-hub/skill-stickman-shorts". O caminho exato do menu pode mudar entre versões do app; se não achar, use o jeito de pedir ao Claude.

Depois **abra uma nova sessão do Claude Code** (ou reinicie o app) para a skill carregar. Confira com
`claude plugin list`: deve aparecer `skill-stickman-shorts@skill-stickman-shorts`, status enabled.

## Como usar

Peça ao Claude Code com suas palavras; a skill é escolhida pela descrição. Na hora de rodar, ela lista o que cada
etapa precisa, detecta o que você já tem e pergunta qual tecnologia usar.

| Você pede | O que acontece |
|---|---|
| "cria um vídeo de boneco de palito" | Ela faz o briefing, propõe dez ideias e monta história, elenco, prompts e narração. |
| "short animado com IA, 30 segundos, ferramentas grátis" | Ela planeja três clipes encadeados e pergunta quais ferramentas você quer para cada capacidade. |
| "canal dark animado, ideias de história" | Ela para nas ideias e dá dez opções para você escolher. |

## Limites

- Ela não gera mídia sozinha; escreve o material e guia as ferramentas que você escolher.
- Não edita um vídeo que você já tem nem baixa vídeos.
- Não promete créditos grátis nem ganhos; as faixas gratuitas mudam.

## Exemplos vistos na fonte (podem estar desatualizados)

Vistos em dois vídeos de novembro de 2026; são exemplos, não requisitos, e podem estar desatualizados:

- Chatbots para história e prompts: ChatGPT (também Gemini ou Claude).
- Imagens e clipes de vídeo: Google Flow (Omni Flash para vídeo, Nano Banana para imagens).
- Narração: ElevenLabs.
- Música: opção de música do Gemini.
- Edição: CapCut (também Premiere ou Final Cut).
- Exemplos por etapa (ferramentas, configurações, padrões de prompt) estão em `skills/stickman-shorts/references/examples.md`; a skill os oferece como opções na hora de rodar.
- Os dois vídeos distribuíam um prompt mestre pronto (por comentário ou página na Hotmart); esta skill não usa nenhum deles e escreve o próprio.

## Atualizar e desinstalar

Atualizar (depois abra uma nova sessão):

```
claude plugin marketplace update skill-stickman-shorts
claude plugin update skill-stickman-shorts@skill-stickman-shorts
```

Desinstalar:

```
claude plugin uninstall skill-stickman-shorts@skill-stickman-shorts
claude plugin marketplace remove skill-stickman-shorts
```

## Licença

[MIT](LICENSE)
