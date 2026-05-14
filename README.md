6-
public class Filme {

    // Atributos
    String titulo;
    String diretor;
    int anoLancamento;
    int duracao;
    double nota;

    // Método para exibir detalhes do filme
    void exibirDetalhes() {
        System.out.println("Título: " + titulo + " (" + anoLancamento + ")");
        System.out.println("Diretor: " + diretor);
        System.out.println("Duração: " + duracaoFormatada());
        System.out.println("Nota: " + nota);
        System.out.println("Recomendado: " + recomendado());
    }

    // Método para formatar duração
    String duracaoFormatada() {
        int horas = duracao / 60;
        int minutos = duracao % 60;
        return horas + "h " + minutos + "m";
    }

    // Método para verificar recomendação
    boolean recomendado() {
        return nota >= 7.0;
    }

    // Método principal
    public static void main(String[] args) {

        Filme filme = new Filme();

        filme.titulo = "Interestelar";
        filme.diretor = "Christopher Nolan";
        filme.anoLancamento = 2014;
        filme.duracao = 169;
        filme.nota = 9.2;

        filme.exibirDetalhes();
    }
}
