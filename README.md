# Simulados IPBM

Site de estudo que lê os seus PDFs de slides no navegador, monta um prompt para uma IA gerar questões só com o conteúdo deles e corrige o simulado na hora. Há também uma aba de relatório com o seu desempenho.

Não existe servidor nem banco de dados. Os PDFs, as questões e o histórico de cada pessoa ficam apenas no navegador dela.

## Como publicar no GitHub Pages

1. Crie um repositório público no GitHub (por exemplo `simulados-ipbm`).
2. Envie para a raiz do repositório o arquivo `index.html` e a pasta `assets`.
3. Baixe o brasão e salve com o nome `brasao-bm.png` dentro da pasta `assets`:
   https://commons.wikimedia.org/wiki/File:Bras%C3%A3o_Brigada_Militar_do_Rio_Grande_do_Sul.png
   Se o arquivo não estiver lá, o site tenta carregar o brasão direto do Wikimedia.
4. No repositório, abra **Settings > Pages**, em **Source** escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`, e salve.
5. Em alguns minutos o site fica em `https://SEU-USUARIO.github.io/simulados-ipbm/`. É esse link que você compartilha.

## Como usar

1. Aba **Documentos**: suba os PDFs e marque os que entram no simulado.
2. Aba **Simulado**: escolha quantidade, alternativas e nível, clique em "Montar e copiar prompt", cole na sua IA, copie a resposta e cole no passo 3.
3. O site descarta qualquer questão cujo trecho de prova não exista nos seus slides.
4. Aba **Relatório**: aproveitamento por disciplina, evolução, cobertura do conteúdo e questões mais erradas.

## Documentos fixos, sem subir PDF toda vez

Os PDFs que você sobe ficam guardados no navegador e não precisam ser enviados de novo, e o site pede ao navegador para proteger esses dados contra limpeza automática. Para que qualquer pessoa que abrir o link já encontre os documentos:

1. Suba todos os PDFs no site e, na aba **Documentos**, clique em **Exportar biblioteca**.
2. Salve o arquivo baixado como `assets/biblioteca.json` no repositório e faça o commit.
3. Pronto: todo mundo que abrir o link vê os documentos sozinhos, marcados como "biblioteca".

Atenção: com um repositório público, o texto dos slides fica visível para qualquer pessoa. Só publique a biblioteca se o material puder ser compartilhado.

## Observações

- PDFs escaneados (só imagem) não têm texto e não funcionam.
- Use o backup na aba Relatório para levar seus dados para outro aparelho.
- Ferramenta de estudo sem vínculo oficial com a Brigada Militar do RS. Mantenha esse aviso se compartilhar.
