# Tema 05: Processos e Tarefas na Linguagem C

**Data:** 30/11/2026 | **Status:** Em revisão

## 1. O Roadmap da Matéria

1. **Tema 1 - Apresentação da Disciplina:** Visão geral da linguagem C e sua importância na programação de sistemas.

2. **Tema 2 - Bibliotecas e APIs para Linguagem C:** Fases de compilação, ponteiros, time.h, gráficos BGI, OpenGL/GLUT e eventos.

3. **Tema 3 - Entradas e Saídas em Linguagem C:** E/S pelo console, padronização ANSI C e UNIX/POSIX, e manipulação de arquivos de texto e binários.

4. **Tema 4 - Portas de Hardware e de Comunicação em C:** Comunicação serial RS-232, microcontroladores, PWM, sensores, Sockets TCP/UDP, HTTP e MQTT.

5. **Tema 5 - Processos e Tarefas na Linguagem C:** Criação de processos com `fork()`, programação concorrente com Pthreads, sincronização de dados e deadlocks.

## 2. Processos e Criação com `fork()`

### Programa vs. Processo e Estrutura na Memória

* **Programa:** É o conjunto estático de instruções guardado em disco.

* **Processo:** É o programa em execução ativa na memória, identificado pelo seu **PID** (Process ID).

Cada processo ocupa quatro segmentos principais na memória:

1. **Stack (Pilha):** Guarda variáveis locais, parâmetros de funções e endereços de retorno.

2. **Heap:** Área reservada para alocação dinâmica de memória (`malloc`, `calloc`).

3. **Data (Dados):** Armazena variáveis globais e estáticas.

4. **Text:** Contém o código executável compilado (observação: registradores e contador de programa pertencem ao contexto do processo no PCB, e não ao segmento Text).

### Estados do Processo e PCB

Um processo transita por cinco estados: **Iniciado**, **Pronto**, **Executando**, **Esperando/Bloqueado** e **Terminado**. Quando um processo bloqueado termina de esperar uma operação de E/S, ele volta primeiro para o estado **Pronto** (aguardando a CPU), nunca direto para Executando.

O sistema operacional controla tudo usando o **PCB (Process Control Block)**, que reúne 10 informações essenciais: estado do processo, privilégios, ID do processo (PID), ponteiro para o processo-pai, contador de programa, registradores da CPU, informações de agendamento, gerenciamento de memória, informações contábeis e status de entrada e saída.

### A Função `fork()`, Isolamento e IPC

A chamada `fork()` cria um novo processo-filho como cópia do processo-pai. A partir do ponto exato da chamada, pai e filho seguem executando em paralelo, diferenciados pelo valor retornado:

| Retorno de `fork()` | Quem recebe | Significado | 
| ----- | ----- | ----- | 
| `0` | Processo-filho | Indica que o código atual está rodando no filho. | 
| `> 0` (PID do filho) | Processo-pai | Informa ao pai qual é o identificador do filho criado. | 
| `-1` | Processo-pai | Erro na criação do processo. | 

* **Isolamento de memória e Copy-on-Write (CoW):** Pai e filho têm espaços de memória independentes. Mesmo usando a otimização Copy-on-Write (que só duplica uma página de memória física quando um deles tenta modificá-la), alterar uma variável global no filho **não** muda a variável no pai.

* **IPC (Comunicação entre Processos):** Como os processos são isolados e não compartilham variáveis globais automaticamente, trocar dados entre eles exige mecanismos explícitos de IPC, como **pipes** e **memória compartilhada**.

* **Vantagens e desvantagens do `fork()`:** Facilita paralelização, reaproveita código e garante forte isolamento (se um filho travar, não derruba o resto). Em contrapartida, consome mais memória, duplica recursos, gera maior overhead e torna a comunicação entre processos mais complexa.

### Servidor TCP com `fork()`

Em servidores de rede com sockets (`SOCK_STREAM` para TCP e `SOCK_DGRAM` para UDP), o `fork()` permite atender vários clientes ao mesmo tempo com isolamento entre conexões:

1. O servidor executa `socket()`, `bind()`, `listen()` e aguarda em `accept()`.

2. Quando um cliente conecta, o pai chama `fork()`.

3. O **processo-filho** fecha o socket de escuta principal e cuida exclusivamente do socket daquele cliente (`read()` / `write()`).

4. O **processo-pai** fecha o socket do cliente delegado e volta imediatamente para o `accept()` esperando novas conexões.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>

int main() {
    pid_t pid = fork();

    switch (pid) {
        case -1:
            perror("Erro ao criar processo-filho");
            exit(1);
        case 0:
            printf("Processo-filho rodando. Meu PID: %d\n", getpid());
            exit(0);
        default:
            printf("Processo-pai rodando. Meu PID: %d | PID do filho: %d\n", getpid(), pid);
            break;
    }

    return 0;
}
```

## 3. Threads e Biblioteca Pthreads

### Processo vs. Thread e TCB

Um **thread** é uma unidade menor de execução dentro de um processo. Um mesmo processo pode ter vários threads (multithread).

| Característica | Processos (`fork`) | Threads (`Pthreads`) | 
| ----- | ----- | ----- | 
| **Espaço de memória** | Independente (isolado). | Compartilham código, variáveis globais e heap do processo. | 
| **Contexto próprio** | Tudo é próprio. | Cada thread tem sua própria pilha (stack), registradores e contador de programa. | 
| **Custo de criação/troca** | Mais alto (maior consumo de RAM). | Mais leve e rápido. | 
| **Uso típico** | Tarefas CPU-bound ou que exigem isolamento forte. | Tarefas com muita E/S (I/O) e servidores web atendendo várias requisições. | 

O gerenciamento interno de cada thread é feito pelo **TCB (Thread Control Block)**, composto por 6 elementos: Thread ID, estados do thread, informações da CPU, prioridade, ponteiro para o processo dono e ponteiros para outros threads.

### Tipos e Modelos de Mapeamento

Threads podem rodar no nível de **usuário** (mais rápidos para trocar contexto, mas o kernel não os enxerga separadamente) ou no nível de **kernel** (gerenciados pelo sistema operacional). Os modelos de mapeamento entre eles são:

* **Muitos para um (M:1):** Vários threads de usuário mapeados para um único thread do kernel. Não há paralelismo real em múltiplos núcleos, e se um thread bloquear em I/O, trava todo o processo.

* **Um para um (1:1):** Cada thread de usuário corresponde a um thread do kernel. Permite paralelismo real em multiprocessadores, mas custa mais recursos.

* **Muitos para muitos (M:N):** Modelo híbrido que distribui vários threads de usuário sobre um conjunto menor ou igual de threads do kernel.

### POSIX e Pthreads em C

O padrão **POSIX** (Portable Operating System Interface, especificação IEEE 1003.1c) define a biblioteca **Pthreads** (`<pthread.h>`), organizada em quatro grupos: gerenciamento de threads, mutexes, variáveis de condição e sincronização. Principais tipos e prefixos: `pthread_`, `pthread_t`, `pthread_attr_t`, `pthread_mutex_t`, `pthread_mutexattr_t`, `pthread_cond_t`, `pthread_condattr_t`, `pthread_key_t` e `pthread_once_t`.

* **`pthread_create(&id, attr, start_routine, arg)`:** Cria o thread indicando o ponteiro da função que ele vai executar (`start_routine`) e o argumento passado via ponteiro genérico `void*`. Retorna `0` em caso de sucesso e valor diferente de zero em erro.

* **`pthread_join(id, NULL)`:** Faz o thread chamador (geralmente o `main`) esperar a finalização de um thread específico antes de continuar.

* **Formas de encerrar um thread:** Retorno normal da função, chamada explícita a `pthread_exit()`, cancelamento externo com `pthread_cancel()`, encerramento do processo inteiro via `exit()`/`exec()`, ou término da função `main()` sem usar `pthread_join()` ou `pthread_exit()` (o que derruba todos os threads restantes).

* **Compilação no Linux (GCC):** Exige a flag `-pthread` (ex.: `gcc programa.c -o programa -pthread`).

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

#define NUM_THREADS 5

void *executar_tarefa(void *arg) {
    int id = *(int *)arg;
    printf("Thread %d executando tarefa.\n", id);
    pthread_exit(NULL);
}

int main() {
    pthread_t threads[NUM_THREADS];
    int ids[NUM_THREADS];

    for (int i = 0; i < NUM_THREADS; i++) {
        ids[i] = i;
        if (pthread_create(&threads[i], NULL, executar_tarefa, &ids[i]) != 0) {
            printf("Erro ao criar thread %d\n", i);
            return 1;
        }
    }

    for (int i = 0; i < NUM_THREADS; i++) {
        pthread_join(threads[i], NULL);
    }

    printf("Todos os threads finalizaram.\n");
    return 0;
}
```

## 4. Sincronização de Threads e Deadlocks

### Race Condition e Seção Crítica

Como threads compartilham variáveis globais e heap, a maior desvantagem desse modelo é o risco de **Race Condition (Condição de Corrida)**: quando dois ou mais threads leem e alteram o mesmo dado ao mesmo tempo sem sincronização, o resultado final fica imprevisível (por exemplo, uma variável que começa em 10, sofre um incremento e um decremento simultâneos e acaba valendo 9 ou 11 em vez de 10).

A **Seção Crítica** é o trecho exato do código onde o recurso compartilhado é acessado ou modificado (estruturada em entrada, seção crítica, saída e código restante). Uma solução válida para seção crítica deve cumprir **3 requisitos**:

1. **Exclusão mútua:** Apenas um thread ou processo pode estar dentro da seção crítica por vez.

2. **Progresso:** Se ninguém estiver na seção crítica e algum thread quiser entrar, a escolha de quem entra não pode ser adiada para sempre.

3. **Espera limitada:** Existe um limite máximo de vezes que outros threads podem passar na frente antes de um thread solicitante conseguir entrar.

### Mecanismos Clássicos e de Pthreads

* **TestAndSet:** Instrução atômica de hardware usada para criar bloqueios; provoca espera ocupada (*busy waiting*), consumindo CPU enquanto aguarda.

* **Solução de Peterson:** Solução clássica em software para dois processos usando duas variáveis compartilhadas (`flag` para indicar intenção de entrar e `turn` para indicar a vez). Também gera espera ocupada e tem limitações em CPUs modernas.

* **Semáforos:** Usam operações atômicas `wait` e `signal`. O **semáforo binário** assume valores `0` e `1`, enquanto o **semáforo de contagem** controla a quantidade de recursos disponíveis (ex.: permitir no máximo 5 acessos simultâneos e bloquear o 6º até liberar uma vaga).

* **Mutex (`pthread_mutex_t`):** Mecanismo de trava exclusivo usado para garantir a exclusão mútua na seção crítica. Funções principais: `pthread_mutex_init()` (ou `PTHREAD_MUTEX_INITIALIZER`), `pthread_mutex_lock()`, `pthread_mutex_unlock()` e `pthread_mutex_destroy()`.

* **Variáveis de Condição (`pthread_cond_t`):** Trabalham sempre em conjunto com um mutex e uma condição lógica (predicado). Permitem que um thread durma aguardando um evento com `pthread_cond_wait()` e seja acordado por outro com `pthread_cond_signal()`, como no clássico problema **produtor-consumidor** com buffer circular.

* **Bloqueios de Leitura e Escrita (`pthread_rwlock_t`):** Com `pthread_rwlock_rdlock()`, `pthread_rwlock_wrlock()` e `pthread_rwlock_unlock()`, permitem que vários threads leiam o recurso ao mesmo tempo, mas exigem acesso exclusivo quando algum thread precisa escrever.

### Sequência Padrão de Implementação com Pthreads e Mutex

1. Declarar as variáveis de thread (`pthread_t`) e o mutex (`pthread_mutex_t`).

2. Criar a função que será executada pelos threads.

3. Inicializar o mutex antes de iniciar os threads.

4. Criar os threads com `pthread_create()`.

5. Proteger **toda** a operação sensível (como verificar o saldo e efetuar o saque) entre `pthread_mutex_lock()` e `pthread_mutex_unlock()`, aguardando com `pthread_join()` e destruindo o mutex no final.

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

#define NUM_CLIENTES 10

int saldo = 10000;
pthread_mutex_t trava_saldo = PTHREAD_MUTEX_INITIALIZER;

void *realizar_saque(void *arg) {
    int valor = *(int *)arg;

    // Protege junto a verificacao e a alteracao do saldo
    pthread_mutex_lock(&trava_saldo);

    if (saldo >= valor) {
        saldo -= valor;
        printf("Saque de %d aprovado. Saldo restante: %d\n", valor, saldo);
    } else {
        printf("Saque de %d negado: fundos insuficientes (saldo: %d).\n", valor, saldo);
    }

    pthread_mutex_unlock(&trava_saldo);
    pthread_exit(NULL);
}

int main() {
    pthread_t clientes[NUM_CLIENTES];
    int valores[NUM_CLIENTES] = {1500, 2000, 1200, 1800, 1000, 1500, 900, 800, 700, 600};

    for (int i = 0; i < NUM_CLIENTES; i++) {
        pthread_create(&clientes[i], NULL, realizar_saque, &valores[i]);
    }

    for (int i = 0; i < NUM_CLIENTES; i++) {
        pthread_join(clientes[i], NULL);
    }

    pthread_mutex_destroy(&trava_saldo);
    return 0;
}
```

### Deadlocks (Impasses)

Um **Deadlock** acontece quando dois ou mais threads ou processos ficam bloqueados para sempre esperando recursos que estão presos uns nos outros (por exemplo, o Thread A trava o Mutex 1 e espera o Mutex 2, enquanto o Thread B trava o Mutex 2 e espera o Mutex 1).

Para um deadlock ocorrer, **4 condições necessárias** precisam existir ao mesmo tempo:

1. **Exclusão mútua:** O recurso só pode ser usado por um processo por vez.

2. **Posse e espera (Hold and wait):** Um processo segura pelo menos um recurso enquanto espera outro.

3. **Sem preempção:** O recurso não pode ser tomado à força; só é liberado voluntariamente.

4. **Espera circular:** Existe uma cadeia fechada de processos onde cada um espera um recurso retido pelo próximo.

**Estratégias de tratamento:**

* **Prevenção:** Quebrar pelo menos uma das 4 condições necessárias antes que o impasse aconteça.

* **Evitar (Estado seguro):** Só conceder recursos quando o sistema garante que continuará em um estado seguro.

* **Detecção e recuperação:** Deixar ocorrer, detectar o ciclo e recuperar encerrando todos os processos envolvidos, encerrando um por vez, usando preempção com seleção de vítimas e reversão (cuidando para evitar *starvation*).

* **Algoritmo de avestruz:** Ignorar o problema quando a chance de deadlock é muito baixa e o custo de preveni-lo constantemente seria alto demais para o sistema operacional.

## Pontos de Atenção

> **Pegadinha de Prova:** Não misture conceitos parecidos: **Exclusão mútua** é a propriedade (só um por vez); **Mutex** e **Semáforo** são mecanismos usados para implementar sincronização; **Race Condition** é o problema de dados corrompidos por acesso concorrente sem trava; **Deadlock** é o travamento mútuo (impasse). Também não confunda os **3 requisitos da seção crítica** (exclusão mútua, progresso e espera limitada) com as **4 condições do deadlock** (exclusão mútua, hold and wait, sem preempção e espera circular).
> **Conceito Chave:** Processos criados com `fork()` têm espaços de memória isolados: eles **não** compartilham variáveis globais automaticamente, mesmo usando Copy-on-Write. Para trocar ou dividir dados entre processos independentes é obrigatório usar mecanismos de **IPC**, como pipes ou memória compartilhada. Já os threads dentro do mesmo processo compartilham globais e heap automaticamente, mas cada um mantém sua própria pilha e registradores.