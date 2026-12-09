# Revisão CFC Express 2026.3 — página de aulas

Página de aulas (não é página de venda) com as lives da revisão. O vídeo toca dentro da própria página e cada aula tem o material de apoio em PDF.

- `index.html`: a página inteira (HTML + CSS + JS, sem build).
- `materiais/`: os PDFs. A "Lista 2 de questões" de Português é o mesmo arquivo nas aulas 2 e 5, porque os dois PDFs que vieram eram idênticos. O mesmo vale para a "Lista 3", nas aulas 8 e 11 (em 09/12 veio de novo, idêntica).
- `img/logo-cfc-academy-branco.svg`: logo copiado de `site-cfcacademy/metodo-3r-cfc/img/`.
- `.github/workflows/deploy.yml`: publicação no GitHub Pages por Actions (igual ao grupo grátis).

## Como pôr aula nova

1. Abra o `index.html` e procure `const AULAS`.
2. Na aula, preencha `youtube:` com o código do vídeo (o que vem depois de `watch?v=`) e `data:` com o dia e a hora da live em Brasília (`"2026-12-02T20:00"`).
3. Material: copie o PDF para `materiais/` com nome sem acento e acrescente `{ nome:"Slides da aula 9", arquivo:"aula-09-....pdf", paginas:NN }`.
4. Para aula nova que ainda não está na lista, copie uma linha e troque `n`, `semana`, `tema`, `data` e `youtube`.

O resto a página faz sozinha, pela data e hora:
- Antes da live aparece "Ao vivo dia 30/11 às 19h", e no dia, "Ao vivo hoje às 19h".
- De 10 minutos antes até 2h30 depois do início, aparece "Ao vivo agora" e a aula sobe para o topo.
- Depois disso, a aula aparece como "Gravada". A duração só aparece se `duracao` (em minutos) estiver preenchida.
- A página abre na semana em que tem live hoje ou agora. Fora disso, abre na semana da última aula gravada.
- Link direto: `...#aula-4` abre a semana certa e rola até a aula; `...#semana-3` abre a semana.

Para o vídeo tocar dentro da página, o vídeo no YouTube precisa estar como Público ou Não listado e com "Permitir incorporação" ligado. Em 27/11 todas as 10 estavam públicas e liberadas.

## Situação em 27/11/2026

- Aulas 1 a 6 gravadas, todas com material.
- Aulas 7 a 11 são lives agendadas (30/11, 01/12, 02/12, 07/12 e 08/12), ainda sem material. A aula 9 (Reforma tributária e contabilidade pública, qua 02/12 às 20h) entrou em 27/11.
- Aula 12 (Matemática financeira, prof. Claudinei Oliveira) entrou em 09/12. Não foi live: o vídeo foi publicado no canal na segunda 07/12 às 22h11, e é essa a data na lista. Com ela, as 12 aulas estão com vídeo e material.
- Publicada em 27/11 no repo público `patrickalvesmg-jpg/cfc-revisao-express` (a própria pasta é o repo: editar, commit e `git push`).
- **Endereço: https://revisao.cfcacademy.com.br** (DNS e domínio no Pages configurados pelo lado deles em 27/11, com HTTPS forçado). O endereço github.io redireciona para ele. Com deploy por Actions, o domínio fica nas configurações do Pages, sem arquivo CNAME no repo.
- Fora do Google: `noindex` no index.html e `robots.txt` bloqueando `/materiais/`.
- Celular (até 759 px): tudo centralizado, e a próxima aula tem um botão "Ver aula" ("Assistir agora" durante a live).
- Para conferir se uma mudança subiu, use o endereço do domínio: o github.io ficou preso no cache e redireciona.

Rodapé com "Este site não é o site oficial do Conselho Federal de Contabilidade (CFC)", igual às outras páginas.
