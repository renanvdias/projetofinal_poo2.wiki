Podemos observar nesse projeto a utilização de alguns princípios de projeto, dentre eles estão:
* Responsabilidade Única
* Inversão de Dependência
* Princípio de Demeter

## Responsabilidade Única
Podemos observar que o projeto como um todo usa o princípio Responsabilidade Única, fazendo com que as classes tenham uma única responsabilidade ou função bem definida, nesse projeto temos por exemplo as classes no pacote model (como Livro, Usuario, Emprestimo). Cada uma dessas classes é responsável por representar um único conceito no domínio do problema. Por exemplo, a classe Livro é responsável por manter informações específicas de um livro, como título, autor e ISBN. Isso significa que qualquer mudança nas regras ou comportamentos relacionados a um livro será feita nas classes Livro e não em outras partes do código. Além disso, cada classe de relatório também segue o princípio Responsabilidade Única. A classe base RelatorioTemplate fornece a estrutura comum para a geração de relatórios, como cabeçalho e rodapé. As classes derivadas, como RelatorioLivros e RelatorioEmprestimos, são responsáveis por fornecer conteúdo específico para seus respectivos relatórios. Isso mantém a responsabilidade de geração de relatórios separada da lógica de conteúdo do relatório.
```java
public class Livro {
    private String id;
    private String titulo;
    private String autor;

    public Livro(String id, String titulo, String autor) {
        this.id = id;
        this.titulo = titulo;
        this.autor = autor;
    }

    // Getters e Setters
    public String getId() {
        return id;
    }

    public String getTitulo() {
        return titulo;
    }

    public String getAutor() {
        return autor;
    }
}
```
```java
public class RelatorioEmprestimos extends RelatorioTemplate {
    BibliotecaManager bibliotecaManager = BibliotecaManager.getInstance();
    List<Emprestimo> emprestimos = bibliotecaManager.getEmprestimos();

    @Override
    protected String gerarCabecalho() {
        return "Relatório de Empréstimos Cadastrados\n";
    }

    @Override
    protected String gerarConteudo() {
        StringBuilder conteudo = new StringBuilder("Emprestimos realizados:\n");
        for (Emprestimo emprestimo : emprestimos) {
            SimpleDateFormat dateFormat = new SimpleDateFormat("dd/MM/yyyy");
            String dataFormatada = dateFormat.format(emprestimo.getDataDevolucao());
            conteudo.append("Nome do usuário: ").append(emprestimo.getUsuario())
                    .append(", Livro: ").append(emprestimo.getLivro())
                    .append(", Data de devolução: ").append(dataFormatada).append("\n");
        }
        return conteudo.toString();
    }

    @Override
    protected String gerarRodape() {
        return getRodapeComum();
    }
}
```
## Inversão de Dependências
Nesse projeto, um exemplo notável da aplicação do princípio da Inversão de Dependências ocorre na classe **AdaptadorLivroOnline**, onde a dependência **GoogleBooksService** é injetada no construtor dessa classe. Isso significa que a classe depende de uma abstração (ou interface) **LivroOnlineAdapter** em vez de detalhes concretos, seguindo o princípio da Inversão de Dependências.

A classe **AdaptadorLivroOnline** não está diretamente acoplada a essa implementação concreta, tornando o código mais flexível e permitindo substituir **GoogleBooksService** por outra implementação que cumpra a mesma interface, se existir, sem a necessidade de alterar o código da classe **AdaptadorLivroOnline.**
```java
public class AdaptadorLivroOnline implements LivroOnlineAdapter {
    private GoogleBooksService googleBooksService;

 public AdaptadorLivroOnline(GoogleBooksService googleBooksService) {
        this.googleBooksService = googleBooksService;
    }

    @Override
    public Livro buscarLivroOnlinePorISBN(String isbn) {
        try {
            String titulo = googleBooksService.searchTitulo(isbn);
            String autor = googleBooksService.searchAutor(isbn);

            Livro livro = new Livro(isbn, titulo, autor);

            return livro;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
```
## Princípio de Demeter
Nesse projeto, um dos exemplos onde está sendo proporcionado um baixo acoplamento entre os objeto é na classe **BibliotecaManager**, nos métodos adicionarLivro, removerLivro, adicionarEmprestimo, removerEmprestimo, adicionarUsuario e removerUsuario, o princípio de Demeter é seguido, visto que o objeto BibliotecaManager está apenas interagindo com seus objetos vizinhos imediatos, que são as listas livros, emprestimos e usuarios.
```java
public class BibliotecaManager {
    private static BibliotecaManager instance;
    private List<Livro> livros;
    private List<Emprestimo> emprestimos;
    private List<Usuario> usuarios;
    private List<Observer> observadores = new ArrayList<>();

    private BibliotecaManager() {
        livros = new ArrayList<>();
        emprestimos = new ArrayList<>();
        usuarios = new ArrayList<>();
    }
    //...
        public void adicionarLivro(Livro livro) {
        livros.add(livro);
    }

    public void removerLivro(Livro livro) {
        livros.remove(livro);
    }

    public void adicionarEmprestimo(Emprestimo emprestimo) {
        emprestimos.add(emprestimo);
    }

    public void removerEmprestimo(Emprestimo emprestimo) {
        emprestimos.remove(emprestimo);
    }

    public void adicionarUsuario(Usuario usuario) {
        usuarios.add(usuario);
    }

    public void removerUsuario(Usuario usuario) {
        usuarios.remove(usuario);
    }
```