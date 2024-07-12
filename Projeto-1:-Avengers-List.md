# **Descrição do Projeto**

  

**Nome do Projeto:** Avengers List

  

**Objetivo:** Criar um aplicativo de lista usando uma UITableView que exibe uma lista de imagens dos Vingadores. Cada item na lista representa uma imagem de um Vingador e, ao selecionar um item, o usuário é levado para uma tela de detalhe que mostra a imagem selecionada.

**Explicação do Código**

  

1. **Variável** ***pictures***:** Um array que armazenará os nomes dos arquivos de imagem que começam com “avengers”.

2. **viewDidLoad()**:**

•  Configura a barra de navegação para usar títulos grandes.

•  Define o título da tela como “Avengers List”.

•  Usa o FileManager para obter o caminho dos recursos do app e lista o conteúdo desse diretório.

•  Adiciona ao array pictures os nomes dos arquivos que começam com “avengers” e os ordena.

3. **tableView(_:numberOfRowsInSection:):** Retorna o número de imagens no array pictures.

4. **tableView(_:cellForRowAt:)****:**

•  Cria e configura as células da tabela.

•  Define o texto da célula como o nome formatado da imagem correspondente.

5. **tableView(_:didSelectRowAt:)****:**

•  Tenta instanciar o view controller de detalhes (DetailViewController) usando o storyboard.

•  Define a propriedade selectedImage do view controller de detalhes com o nome da imagem selecionada.

•  Empurra o view controller de detalhes para o navigation controller para exibir a tela de detalhe.

6. **formatFileName(_:)****:** Formata o nome do arquivo removendo prefixos e extensões, substituindo hífens por espaços e capitalizando as palavras.

  

**Instruções para Configuração**

  

1. **Imagens:** Adicione as imagens dos Vingadores ao projeto. As imagens devem ter o prefixo “avengers” no nome do arquivo (ex: avengers_ironman.jpg).

2. **Storyboard:**

•  Configure a UITableView no storyboard e defina sua classe personalizada como ViewController.

•  Adicione um protótipo de célula à UITableView com o identifier “*Picture*”.

•  Crie um view controller de detalhe (DetailViewController) e configure seu identifier no storyboard como “*Detail*”.