# Registro de Marca no INPI: Primeiros Passos

Site do curso introdutório para a advocacia: 5 módulos em texto com diagramas, apostila em PDF, avaliação final com 8 questões e emissão de certificado. É a segunda capacitação da série; a primeira é o curso Advocacia Estratégica no Pós-Registro de Marcas.

## Estrutura

```
index.html        página única do curso (HTML, CSS e JavaScript, com o conteúdo dos módulos)
fig/              diagramas dos módulos (PNG)
material/         apostila do curso em PDF e imagem da capa
.nojekyll         evita que o GitHub Pages processe os arquivos com Jekyll
README.md         este arquivo
```

## Publicar no GitHub Pages

1. Na conta do GitHub, clique em **+ > New repository**, dê o nome `curso-deposito-marcas`, marque **Public** e crie o repositório sem README.
2. Clique em **uploading an existing file**, arraste o conteúdo desta pasta (o `index.html`, o `README.md` e as pastas `fig` e `material`) e clique em **Commit changes**.
3. Vá em **Settings > Pages**, escolha **Deploy from a branch**, branch **main**, pasta **/(root)**, e clique em **Save**.
4. Em alguns minutos o site fica disponível em `https://SEU-USUARIO.github.io/curso-deposito-marcas/`.

## Ajustes do curso

No início do `<script>` do `index.html` há um bloco de configuração:

```js
const CONFIG = {
  cargaHoraria: '',            /* ex.: '4 horas' — vazio omite a frase no certificado */
  coordenacao: 'Coordenação do curso',
  instituicao: 'Instituição certificadora',
  notaMinima: 6                /* acertos exigidos, de 8 */
};
```

- `cargaHoraria`: texto que aparece no certificado ("com carga horária total de ...").
- `coordenacao` e `instituicao`: nomes que aparecem sobre as linhas de assinatura.
- `notaMinima`: número de acertos exigido para aprovação.

### Conteúdo dos módulos

O texto dos módulos está na lista `MODS`, no mesmo script. Cada módulo tem título (`t`), ementa (`d`), objetivos (`obj`) e uma lista de blocos (`b`):

- `{"t": "h", "x": "..."}`: subtítulo
- `{"t": "p", "x": "..."}`: parágrafo (use `**negrito**` e `*itálico*`)
- `{"t": "ul", "x": [...]}` e `{"t": "ol", "x": [...]}`: listas
- `{"t": "box", "k": "atencao" | "pratica" | "resumo", "title": "...", "x": [...]}`: quadros
- `{"t": "fig", "f": "arquivo.png", "cap": "...", "fonte": "..."}`: figura da pasta `fig`
- `{"t": "tab", "cap": "...", "head": [...], "rows": [[...]], "fonte": "..."}`: quadro em tabela

As questões da avaliação estão na lista `QS`. Em cada questão, a alternativa correta é sempre a primeira da lista; a página embaralha a ordem na tela.

### Apostila

A apostila fica em `material/apostila-registro-de-marca.pdf` e aparece no menu, na página inicial e no topo de cada módulo, com link para a página em que o módulo começa. Ao trocar por uma versão nova, mantenha o nome do arquivo e, se a paginação mudar, ajuste a lista `APO_PG` (uma página por módulo, do Módulo 1 ao 5):

```js
const APO_PG = [4, 6, 8, 10, 13];
```

## Observações

- O progresso (módulos concluídos e melhor nota) fica salvo no navegador de cada aluno (`localStorage`). Não há banco de dados: o site não registra quem concluiu o curso.
- O certificado é gerado no próprio navegador como um arquivo HTML que abre a janela de impressão; basta escolher "Salvar como PDF" em A4 paisagem. Os dados digitados não são enviados a nenhum servidor.
- O conteúdo segue o Manual de Marcas do INPI (versão de 24/11/2026) e a Portaria Normativa INPI/PR nº 106/2026. Revise-o quando o INPI atualizar essas normas.
