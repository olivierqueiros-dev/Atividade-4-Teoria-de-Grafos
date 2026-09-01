#include <stdio.h>
#include <string.h>

#define N 6

typedef struct {
    char nome;
    int duracao;
    int ES, EF;
    int LS, LF;
    int folga;
} Atividade;

int main() {
    Atividade atividades[N] = {
        {'A', 2, 0, 0, 0, 0, 0},
        {'B', 3, 0, 0, 0, 0, 0},
        {'C', 4, 0, 0, 0, 0, 0},
        {'D', 2, 0, 0, 0, 0, 0},
        {'E', 3, 0, 0, 0, 0, 0},
        {'F', 1, 0, 0, 0, 0, 0}
    };

    int precedencia[N][N] = {0};
    
    precedencia[0][1] = 1;
    precedencia[0][2] = 1;
    precedencia[1][3] = 1;
    precedencia[1][4] = 1;
    precedencia[2][4] = 1;
    precedencia[3][5] = 1;
    precedencia[4][5] = 1;

    for (int i = 0; i < N; i++) {
        int ESmax = 0;
        for (int j = 0; j < N; j++) {
            if (precedencia[j][i] == 1 && atividades[j].EF > ESmax) {
                ESmax = atividades[j].EF;
            }
        }
        atividades[i].ES = ESmax;
        atividades[i].EF = atividades[i].ES + atividades[i].duracao;
    }

    int duracaoProjeto = atividades[N - 1].EF;

    for (int i = N - 1; i >= 0; i--) {
        int LFmin = duracaoProjeto;
        int temSucessor = 0;

        for (int j = 0; j < N; j++) {
            if (precedencia[i][j] == 1) {
                temSucessor = 1;
                if (atividades[j].LS < LFmin) {
                    LFmin = atividades[j].LS;
                }
            }
        }

        atividades[i].LF = temSucessor ? LFmin : duracaoProjeto;
        atividades[i].LS = atividades[i].LF - atividades[i].duracao;
        atividades[i].folga = atividades[i].LS - atividades[i].ES;
    }

    printf("Atividade | Dur | ES | EF | LS | LF | Folga | Critica?\n");
    printf("------------------------------------------------------\n");
    for (int i = 0; i < N; i++) {
        printf("    %c     | %2d  | %2d | %2d | %2d | %2d |  %2d   |   %s\n",
            atividades[i].nome,
            atividades[i].duracao,
            atividades[i].ES,
            atividades[i].EF,
            atividades[i].LS,
            atividades[i].LF,
            atividades[i].folga,
            (atividades[i].folga == 0) ? "Sim" : "Nao");
    }

    printf("\nDuracao minima do projeto: %d dias\n", duracaoProjeto);

    return 0;
}
