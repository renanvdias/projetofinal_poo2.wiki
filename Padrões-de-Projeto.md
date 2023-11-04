Para construção desse sistema foram usadas 5 padrões de projeto:
* Singleton
* Template
* Adapter (Wrapper)
* Abstract Factory
* Observer

## Singleton
Na classe **BibliotecaManager** é utilizado o Singleton para garantir que exista apenas uma única instância dessa classe em toda a aplicação. Com isso, teremos um único ponto de controle que gerencia o estado da biblioteca e os empréstimos em todo o sistema, permitindo acesso global, além disso podemos evitar conflitos de dados que poderiam surgir se várias instâncias da BibliotecaManager fossem criadas. Podemos observar seu uso no trecho abaixo:
```java
public class BibliotecaManager {
    private static BibliotecaManager instance; 

    private BibliotecaManager() {
    livros = new ArrayList<>();
    emprestimos = new ArrayList<>();
    usuarios = new ArrayList<>();
    }

    public static BibliotecaManager getInstance() {
        if (instance == null) {
            instance = new BibliotecaManager();
        }
        return instance;
    }
}
```
## Template
Na classe **RelatorioTemplate** temos a classe abstrata que é a uma estrutura comum para a criação dos relatórios. Nas classes **RelatorioLivros** e **RelatorioEmprestimos**, temos a implementação (através dos metódos herdados da classe abstrata) do conteúdo específico de cada relatório. Na **telaRetorios ** é possível observar a chamada dessas classes e a geração do relatório utilizando a lógica desse padrão de projeto.
```java
public abstract class RelatorioTemplate {
    protected abstract String gerarCabecalho();

    protected abstract String gerarConteudo();

    protected abstract String gerarRodape();

    public final String gerarRelatorio() {
        StringBuilder relatorio = new StringBuilder();
        relatorio.append(gerarCabecalho());
        relatorio.append(gerarConteudo());
        relatorio.append(gerarRodape());
        return relatorio.toString();
    }

    protected String getRodapeComum() {
        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy");
        return "Data do Relatório: " + sdf.format(new Date());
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
```java
        BibliotecaManager bibliotecaManager = BibliotecaManager.getInstance();
        RelatorioEmprestimos relatorioEmprestimos = new RelatorioEmprestimos(bibliotecaManager.getEmprestimos());
        String relatorio = relatorioEmprestimos.gerarRelatorio();
        areaRelatorio.setText(relatorio);
```
## Adapter (Wrapper)
No nosso sistema utilizamos de uma API do Google Books para realizar buscas de livros pelo ISBN (International Standard Book Number) e retornar o título e autor do livro em questão, para fazer a adaptação dos dados retornados pela API para nosso sistema utilizamos do padrão de projeto Adapter, além disso usamos também injeção de depedência da classe **GoogleBookService** na classe **AdaptadorLivroOnline**.
```java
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
## Abstract Factory
Na tela de empréstimo é necessário preencher as ComboBoxes com os usuários e livros cadastrados no sistema, para isso foi utilizado o padrão de projeto Abstract Factory, que tem uma interface chamada ComboBoxFactory que declara dois métodos para criar modelos de ComboBox relacionados, um para usuários e outro para livros, isso ajuda a isolar a criação de objetos de modelos de ComboBox em um local centralizado.
```java
public interface ComboBoxFactory {
    DefaultComboBoxModel<String> criarModeloUsuarios();
    DefaultComboBoxModel<String> criarModeloLivros();
}
```
```java
public class ComboBox implements ComboBoxFactory {
    @Override
    public DefaultComboBoxModel<String> criarModeloUsuarios() {
        DefaultComboBoxModel<String> modelo = new DefaultComboBoxModel<>();
        for (Usuario usuario : BibliotecaManager.getInstance().getUsuarios()) {
            modelo.addElement(usuario.getNome());
        }
        return modelo;
    }

    @Override
    public DefaultComboBoxModel<String> criarModeloLivros() {
        DefaultComboBoxModel<String> modelo = new DefaultComboBoxModel<>();
        for (Livro livro : BibliotecaManager.getInstance().getLivros()) {
            modelo.addElement(livro.getTitulo());
        }
        return modelo;
    }
}
```
```java
public class telaEmprestimo extends javax.swing.JFrame {
    ComboBoxFactory comboBoxFactory = new ComboBox();
    DefaultComboBoxModel<String> usuariosModel = comboBoxFactory.criarModeloUsuarios();
    DefaultComboBoxModel<String> livrosModel = comboBoxFactory.criarModeloLivros();
    public telaEmprestimo() {
        initComponents();
        comboboxUsuarios.setModel(usuariosModel);
        comboboxLivros.setModel(livrosModel);
```
## Observer
A cada modificação, é necessário notificar os usuários do sistema que novos livros foram cadastrados, ou então, notificar um usuário administrador que novos empréstimos foram feitos ou novos usuários foram cadastrados. Desse modo, foi pensando em implementar inicialmente o padrão de projeto Observer. Para essa implementação inicial, iremos notificar (atualizar) a tabela na tela de listagem sempre que a mesma for aberta, pois, nesse caso, a própria tela é o observador, porém, em um contexto futuro, serão adicionados novos observadores.
```java
public interface Observer {
    void atualizarListaLivros(List<Livro> livros);
    void atualizarListaEmprestimos(List<Emprestimo> emprestimos);
}
```
```java
public class BibliotecaManager {
    private List<Observer> observadores = new ArrayList<>();
 public void registrarObservador(Observer observador) {
        observadores.add(observador);
    }

    public void removerObservador(Observer observador) {
        observadores.remove(observador);
    }

    public void notificarObservadores() {
        for (Observer observador : observadores) {
            observador.atualizarListaLivros(livros);
            observador.atualizarListaEmprestimos(emprestimos);
        }
    }
```
```java
public class telaListagem extends javax.swing.JFrame implements Observer {
public telaListagem() {
        initComponents();
        BibliotecaManager.getInstance().registrarObservador(this);
        BibliotecaManager.getInstance().notificarObservadores();
    }
```


