# ETEC Hortolândia — Informática para Internet (Módulo II)

[![Lint](https://github.com/ayuwooh/ETEC-II-2S-2026/actions/workflows/lint.yml/badge.svg)](https://github.com/ayuwooh/ETEC-II-2S-2026/actions/workflows/lint.yml)

Trabalhos e atividades do **Módulo II** do curso Técnico em Informática para Internet — ETEC de Hortolândia (2º semestre de 2026).

> **Status: concluído.** Semestre encerrado em dezembro de 2026. Este repositório não recebe mais atualizações; o marco final é a tag [`2s-2026-final`](https://github.com/ayuwooh/ETEC-II-2S-2026/releases/tag/2s-2026-final).

## Matérias

| Código | Disciplina | Atividades |
|--------|-----------|-----------:|
| [SSI](ssi-seguranca-de-sistemas-da-informacao) | Segurança de Sistemas da Informação | 4 |
| [ECO](eco-etica-e-cidadania-organizacional) | Ética e Cidadania Organizacional | 6 |
| [CNI](cni-computacao-em-nuvem-i) | Computação em Nuvem I | 5 |
| [DMI](dmi-desenvolvimento-para-dispositivos-moveis-i) | Desenvolvimento para Dispositivos Móveis I | 10 |
| [IW2](iw2-interfaces-web-ii) | Interfaces Web II | 15 |
| [SW1](sw1-sistemas-web-i) | Sistemas Web I | 9 |
| [PTCC](ptcc-planejamento-do-tcc) | Planejamento do Trabalho de Conclusão de Curso | 5 |
| **Total** | | **54** |

## Estrutura

Cada disciplina mantém apenas as pastas que têm conteúdo — `atividades/`, `materiais/` e `provas/` — além do `README.md`. Pastas vazias não são versionadas. Convenções de nomenclatura e lint em [AGENTS.md](AGENTS.md).

```text
<disc>/
├── atividades/    # exercícios e práticas
├── materiais/     # slides, apostilas e materiais de aula (quando houver)
├── provas/        # avaliações (quando houver)
└── README.md
```

## Como rodar

- **PHP (SW1)** — copie a atividade para o `htdocs` do XAMPP e acesse via `localhost`.
- **SW1 09 (imobiliária)** — importe `sw1-sistemas-web-i/atividades/09-imobiliaria/database/imobiliaria.sql` no phpMyAdmin e ajuste as credenciais em `conexao.php` se necessário.
- **HTML/JS (IW2)** — abra o `index.html` da atividade no navegador.
- **Dart (DMI)** — `dart run <arquivo>.dart` dentro de `atividades/03-pratica-dart/` ou `atividades/04-beecrowd/`.

## Certificação

Após conclusão dos **Módulos I + II**: **Desenvolvedor de Aplicações Web e Mobile** — concluída no 2º semestre de 2026.

## Ferramentas

- JavaScript (ESLint) · PHP (PHP-CS-Fixer)
- HTML (HTMLHint) · Markdown (markdownlint)
- VS Codium · OnlyOffice
- [opencode](https://opencode.ai) — organização e manutenção do repositório e auxílio nos estudos
- Arch Linux
