SLIDEDECK
=========

Editor de apresentações de slides simples e rápido para Windows 10 e 11. Você cria os slides, escolhe layouts e temas, edita os textos direto na tela, apresenta em tela cheia e exporta tudo como imagens.

Versão: 1.0.0


FUNÇÕES DO PROGRAMA
-------------------

1) Gerenciar slides
   - Botão "+ Slide": cria um novo slide logo depois do slide atual, já com título e texto prontos para editar.
   - Botão "Duplicar": cria uma cópia exata do slide atual.
   - Botão "Excluir": apaga o slide atual (o último slide que sobrar não pode ser excluído).
   - Painel de miniaturas à esquerda, com todos os slides numerados. Clique em uma miniatura para abrir o slide.

2) Layouts
   Quatro modelos de slide, escolhidos no painel da direita:
   - Título: texto centralizado, ideal para capa e encerramento
   - Conteúdo: título no topo e texto logo abaixo
   - Citação: texto centralizado com aspas decorativas grandes
   - Em branco: sem estrutura definida

3) Temas e cores
   - 6 temas prontos: Branco, Escuro, Azul, Verde, Roxo e Cinza.
   - Cor de Fundo personalizada para cada slide.
   - Cor de Destaque personalizada (usada nas faixas do slide e nas aspas da citação).

4) Elementos de texto
   - Quatro tipos para adicionar: Título, Subtítulo, Conteúdo e Citação.
   - Clique no texto, direto no slide, para editar.
   - Lista de elementos do slide no painel da direita, com botão para excluir cada um.

5) Formatação do texto selecionado
   - Tamanho da fonte: de 12px até 72px.
   - Cor do texto.
   - Negrito e itálico.
   - Alinhamento à esquerda, centralizado ou à direita.
   - Os controles aparecem tanto na barra do topo quanto no painel da direita.

6) Apresentar
   - Botão "Apresentar": abre o slide atual em tela cheia.
   - Navegue com as setas do teclado (direita/baixo avançam, esquerda/cima voltam) ou com os botões na tela.
   - Contador de slides no rodapé (por exemplo, 2 / 4).
   - Tecla Esc ou o botão X para sair.

7) Exportar
   - Botão "Exportar": gera uma imagem PNG em alta qualidade (1920 x 1080) de cada slide.
   - Todas as imagens são reunidas em um arquivo ZIP chamado slidedeck-apresentacao.zip.
   - Barra de progresso mostra o andamento da exportação.
   - A exportação precisa de conexão com a internet, pois carrega duas bibliotecas (JSZip e html2canvas) de um servidor externo.

8) Apresentação de exemplo
   - O programa já abre com 4 slides de exemplo (capa, destaques, citação e encerramento) para você ver como funciona e editar em cima.


RECURSOS DO APLICATIVO
----------------------

- Menu do botão direito com: Recortar, Copiar, Colar, Selecionar tudo, Recarregar e Verificar atualizações.
- Sobrepor Janelas: opção no menu do botão direito que mantém o programa sempre por cima das outras janelas.
- Tamanho da janela: abre em 1200 x 800 e não deixa diminuir abaixo de 640 x 480.
- Servidor local interno (porta 34567): o conteúdo do editor vem embutido no próprio programa.
- Atualização automática via GitHub: o programa tem suporte a verificar novas versões, mas essa opção ainda não está configurada nesta versão.
- Interface escura, confortável para os olhos.


OBSERVAÇÃO IMPORTANTE
---------------------

Nesta versão os slides não são salvos automaticamente. Se você fechar o programa, a apresentação é perdida. Exporte as imagens antes de fechar.


TECNOLOGIAS
-----------

- Electron (aplicativo desktop)
- HTML, CSS e JavaScript puro
- JSZip e html2canvas (usadas na exportação)
