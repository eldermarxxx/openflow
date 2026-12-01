# OpenFlow

Construtor visual open-source de apps Flutter. Você monta a tela arrastando widgets, vê o preview ao vivo e exporta um `lib/main.dart` pronto, que roda no emulador com um clique.

> *Visual, open-source Flutter app builder: drag widgets, see a live preview, export a working `main.dart`. Written in TypeScript + React.*

## Arquitetura

O ponto central é que **o app é um documento JSON** (`AppDoc`). Ninguém conversa direto com ninguém: o editor só escreve no documento, e o preview e o gerador de código só leem dele.

```mermaid
flowchart LR
  subgraph Editor["Editor (React)"]
    Palette[Paleta] --> DnD[Arrasta e solta]
    Tree[Árvore de widgets] --> DnD
    Props[Painel de propriedades]
  end

  DnD -->|insertChild / moveNode| Core
  Props -->|updateProps| Core

  subgraph Core["src/core (TypeScript puro, sem React)"]
    Schema["schema.ts<br/>AppDoc + regras do Flutter"]
    History["history.ts<br/>desfazer / refazer imutável"]
  end

  Core --> Preview["Preview (Canvas.tsx)"]
  Core --> Codegen["codegen.ts → lib/main.dart"]
  Codegen --> Runner["runner/ (plugin do Vite)<br/>/api/doctor · /api/run"]
  Runner --> Emu[Emulador Android / Genymotion]
```

| Camada | Onde | O que faz |
|---|---|---|
| Esquema | `src/core/schema.ts` | Tipos do documento (`AppDoc`, `Page`, `WidgetNode`), propriedades editáveis de cada widget e as **regras do Flutter** (quem aceita vários filhos, um filho ou nenhum; quem só pode ficar dentro de Row/Column). |
| Operações | `src/core/schema.ts` | `insertChild`, `moveNode`, `updateProps`, `removeNode`: funções puras e imutáveis que lançam erro quando uma regra é violada. |
| Histórico | `src/core/history.ts` | Desfazer/refazer com `past / present / future`, limitado a 100 estados. |
| Codegen | `src/core/codegen.ts` | Percorre a árvore e gera Dart indentado, com escape de strings e validação de cores e números. |
| UI | `src/ui/` | Paleta com busca, árvore, canvas de preview, arrasta e solta com feedback (verde pode soltar, vermelho mostra o motivo). |
| Runner | `runner/` | Plugin do Vite, só em `npm run dev`. Detecta Flutter, Android SDK, AVDs e Genymotion, grava o projeto em `~/OpenFlowBuilds/<nome>` e abre um terminal que roda o app com hot reload. Se faltar algo, devolve um passo a passo de instalação para o sistema operacional. |

## Decisões de projeto

- **Documento como contrato.** Editor, preview e codegen dependem só do esquema. Dá para trocar a UI ou gerar outro alvo sem mexer no resto.
- **Núcleo sem React.** `src/core` é TypeScript puro, então as regras e o codegen são testados sem montar tela.
- **Regras no domínio, não na UI.** A mesma função (`rejectReason`) decide se um drop é válido e explica por quê. A interface só mostra o resultado.
- **Imutabilidade.** Toda operação devolve uma árvore nova. Isso deixa o desfazer/refazer trivial e evita bug de estado compartilhado.
- **Saída validada por compilador real.** Os testes rodam `dart format` e, se o Flutter estiver instalado, um `flutter analyze` sobre o código gerado com todos os widgets.
- **Runner separado do editor.** Tudo que toca o sistema (processos, arquivos, terminal) fica no plugin do Vite, e os scripts gerados por plataforma têm testes próprios (`runner/scripts.test.ts`).

## Widgets suportados

Column, Row, Stack, ListView, Container, Card, Center, Expanded, Text, Button, Image, Spacer, Divider. Propriedades por grupo (Conteúdo, Layout, Estilo) e propriedades da página (título, cor da AppBar, fundo).

## Stack

TypeScript · React 19 · Vite · Vitest · oxlint · Dart/Flutter (alvo do codegen)

## Como rodar

```bash
npm install
npm run dev     # editor em http://localhost:5173
npm test        # testes unitários (+ validação do Dart gerado, se o Flutter estiver instalado)
npm run build   # checagem de tipos + build de produção
```

Para o botão **▶ Rodar no emulador** você precisa de Flutter e de um emulador Android (Android Studio ou Genymotion). Se faltar algo, o próprio editor mostra como instalar.

## Próximos passos

Várias páginas e navegação, exportar o projeto Flutter em .zip, variáveis de estado e integração com Supabase.

## Licença

Apache 2.0

---

Criado por Elder Marx
