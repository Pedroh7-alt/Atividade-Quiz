# Atividade12
 
#include <stdio.h>
#include <stdlib.h>


void mostrarRegras() {
    printf("\n=== Regras do Quiz ===\n");
    printf("1. O quiz possui 5 perguntas.\n");
    printf("2. Cada pergunta tem 3 alternativas: a, b ou c.\n");
    printf("3. Cada resposta correta vale 2 pontos.\n");
    printf("4. Pontuação máxima: 10 pontos.\n");
    printf("5. Você pode jogar quantas vezes quiser.\n");
    printf("======================\n\n");
}


int iniciarQuiz() {
    char resposta;
    int pontos = 0;

    printf("\n=== Início do Quiz ===\n");


    printf("1. Qual é a capital do Brasil?\n");
    printf("a) São Paulo\nb) Brasília\nc) Rio de Janeiro\n");
    printf("Resposta: ");
    scanf(" %c", &resposta);
    if (resposta == 'b') pontos += 2;


    printf("\n2. Qual é o resultado de 5 + 3?\n");
    printf("a) 6\nb) 8\nc) 9\n");
    printf("Resposta: ");
    scanf(" %c", &resposta);
    if (resposta == 'b') pontos += 2;


    printf("\n3. Quem escreveu 'Dom Casmurro'?\n");
    printf("a) Machado de Assis\nb) José de Alencar\nc) Clarice Lispector\n");
    printf("Resposta: ");
    scanf(" %c", &resposta);
    if (resposta == 'a') pontos += 2;

   
    printf("\n4. Qual é o maior planeta do sistema solar?\n");
    printf("a) Terra\nb) Júpiter\nc) Marte\n");
    printf("Resposta: ");
    scanf(" %c", &resposta);
    if (resposta == 'b') pontos += 2;

  
    printf("\n5. Qual elemento químico tem símbolo 'O'?\n");
    printf("a) Ouro\nb) Oxigênio\nc) Osmio\n");
    printf("Resposta: ");
    scanf(" %c", &resposta);
    if (resposta == 'b') pontos += 2;

    return pontos;
}

void mostrarResultado(int pontos) {
    printf("\n=== Resultado Final ===\n");
    printf("Pontuação: %d/10\n", pontos);

    if (pontos <= 4) {
        printf("Comentário: Precisa estudar mais!\n");
    } else if (pontos <= 8) {
        printf("Comentário: Muito bem!\n");
    } else {
        printf("Comentário: Excelente, parabéns!\n");
    }
    printf("=======================\n");
}

int main() {
    int opcao;
    int pontuacao;
    char jogarNovamente;

    do {
        printf("\n=== Menu Inicial ===\n");
        printf("1 - Iniciar Quiz\n");
        printf("2 - Ver Regras\n");
        printf("3 - Sair\n");
        printf("Escolha uma opção: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                do {
                    pontuacao = iniciarQuiz();
                    mostrarResultado(pontuacao);

                    printf("\nDeseja jogar novamente? (s/n): ");
                    scanf(" %c", &jogarNovamente);
                } while (jogarNovamente == 's' || jogarNovamente == 'S');
                break;

            case 2:
                mostrarRegras();
                break;

            case 3:
                printf("Saindo do programa...\n");
                break;

            default:
                printf("Opção inválida. Tente novamente.\n");
        }
    } while (opcao != 3);

    return 0;
}
