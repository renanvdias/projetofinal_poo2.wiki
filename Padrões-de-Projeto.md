Para construção desse sistema foram usadas 5 padrões de projeto:
* Singleton
* Template
* Adapter (Wrapper)
* Abstract Factory
* Observer

## Singleton
Na classe **BibliotecaManager** é utilizado o Singleton para garantir que exista apenas uma única instância dessa classe em toda a aplicação. Com isso, teremos um único ponto de controle que gerencia o estado da biblioteca e os empréstimos em todo o sistema, permitindo acesso global. Podemos observar seu uso no trecho abaixo:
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
        BibliotecaManager bibliotecaManager = BibliotecaManager.getInstance();
        RelatorioEmprestimos relatorioEmprestimos = new RelatorioEmprestimos(bibliotecaManager.getEmprestimos());
        String relatorio = relatorioEmprestimos.gerarRelatorio();
        areaRelatorio.setText(relatorio);
```