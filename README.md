ï»¿# OSWork v6.2 ê¢â¬â Sua IA precisa de um sistema

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Curso do INEMA.CLUB PRO no `formato-curso-v6` (6.2, perfil têÂ©cnico). ConteêÂºdo **integral do OSWork v2**
(`inematds/oswork`): uma aula curta por têÂ³pico do v2, com o texto completo do têÂ³pico no material complementar
de cada aula. O OSWork v6 (7 aulas para leigo) êÂ© outro curso e continua separado.

- Abrir: `landing.html` ou `curso.html#trilha` ê¢â¬â funciona offline e guarda o progresso no navegador.
- Estado atual: **curso completo ê¢â¬â 8 mêÂ³dulos, 49 aulas** (auditoria 10/10 em todas; aula 49 = SSH, gh e GitHub Pages). Ainda sem teste com pessoas reais.

## Mais no INEMA.CLUB

- [Ficha deste curso](https://www.inema.club/cursos/288-oswork-v6-2-sua-ia-precisa-de-um-sistema/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.inema.club/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.inema.club/cursos/)

## Como êÂ© feito

| Arquivo | Papel |
|---|---|
| `aulas/aula-N.html` | nêÂºcleo da aula (ê¢â°Â¤900 palavras, ~15 min), escrito êÂ  mêÂ£o |
| `scripts/complementar.py` | gera o material complementar entre `<!--COMP-->` e `<!--/COMP-->` direto do `modulos.py` do v2 |
| `context/glossario.json` | uma definiêÂ§êÂ£o por termo têÂ©cnico; o complementar marca os termos com ela |
| `scripts/semear-traducao.py` | prêÂ©-carrega EN/ES com as traduêÂ§êÂµes revisadas do v2 |
| `scripts/pos-traducao.py` | depois de traduzir: links dos arquivos de treino por idioma e mensagens do Windows em EN/ES nas telas de terminal |
| `scripts/conferir-codigo.py` | confere que os comandos copiêÂ¡veis sêÂ£o iguais em PT, EN e ES |
| `materiais/treino{,-en,-es}/` | arquivos de treino que as aulas baixam com `curl` |
| `context/cmd-convencoes.md` | tabela Bash ê¢â â cmd usada na ediêÂ§êÂ£o 1.5 (Windows no cmd, VPS em Linux) |
| `curso.html` | montado ê¢â¬â nêÂ£o editar êÂ  mêÂ£o |

Atualizar (atenêÂ§êÂ£o: desde a 1.5.1 o material complementar das aulas 13ê¢â¬â49 foi adaptado ao cmd êÂ  mêÂ£o; rodar `complementar.py` volta o texto do v2 com Bash/WSL): `python3 scripts/complementar.py` ê¢â â `python3 ~/.claude/skills/formato-curso-v6/scripts/montar-curso.py .`
ê¢â â `python3 scripts/semear-traducao.py` ê¢â â `python3 ~/.claude/skills/formato-curso-v6/scripts/traduzir-curso.py . en es`
ê¢â â `python3 scripts/pos-traducao.py` ê¢â â `python3 scripts/conferir-codigo.py`
ê¢â â `auditar-curso.cjs` e `testar-motor.cjs` em `curso.html`, `en/curso.html` e `es/curso.html`.

<!-- inema-backlink:v1 -->
## Mais no INEMA.CLUB

- [Ficha completa deste curso](https://www.inema.club/cursos/288-oswork-v6-2-sua-ia-precisa-de-um-sistema/)
- [Guia: como aprender inteligêÂªncia artificial](https://www.inema.club/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.inema.club/cursos/)
<!-- /inema-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>