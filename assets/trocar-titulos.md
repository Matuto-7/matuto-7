# Trocar só os títulos 01 a 06 no README

1. Coloque os 6 arquivos `.svg` em `assets/titles/` do repositório `matuto-7`.
2. No README, troque **apenas** estas 6 linhas (o resto fica intacto):

| Linha atual | Nova linha |
|---|---|
| `## 01 // Sobre` | `## ![01 // Sobre](assets/titles/sobre.svg)` |
| `## 02 // Arsenal` | `## ![02 // Arsenal](assets/titles/arsenal.svg)` |
| `## 03 // Missões` | `## ![03 // Missões](assets/titles/missoes.svg)` |
| `## 04 // Open source` | `## ![04 // Open source](assets/titles/open-source.svg)` |
| `## 05 // Formação e aprendizado` | `## ![05 // Formação e aprendizado](assets/titles/formacao.svg)` |
| `## 06 // Próximos passos` | `## ![06 // Próximos passos](assets/titles/proximos-passos.svg)` |

Terminal (Kali), a partir da raiz do repo:

```bash
mkdir -p assets/titles && cp /caminho/dos/svgs/*.svg assets/titles/
sed -i \
 -e 's|^## 01 // Sobre$|## ![01 // Sobre](assets/titles/sobre.svg)|' \
 -e 's|^## 02 // Arsenal$|## ![02 // Arsenal](assets/titles/arsenal.svg)|' \
 -e 's|^## 03 // Missões$|## ![03 // Missões](assets/titles/missoes.svg)|' \
 -e 's|^## 04 // Open source$|## ![04 // Open source](assets/titles/open-source.svg)|' \
 -e 's|^## 05 // Formação e aprendizado$|## ![05 // Formação e aprendizado](assets/titles/formacao.svg)|' \
 -e 's|^## 06 // Próximos passos$|## ![06 // Próximos passos](assets/titles/proximos-passos.svg)|' \
 README.md
git diff --stat
```
