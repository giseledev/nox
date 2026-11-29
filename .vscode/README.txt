NOX - linguagem matemática para equações do segundo grau
=========================================================

O QUE É
-------
A NOX é uma linguagem de domínio específico, feita para ENSINAR equações do
segundo grau. Em vez de devolver só o resultado, ela devolve o raciocínio:
fórmula, substituição, cálculo e conclusão, passo a passo.

Ela vem com uma tela (frontend) que mostra esse passo a passo em casinhas,
como um tabuleiro, e desenha o gráfico da parábola.

FUNÇÕES DA LINGUAGEM
--------------------
  BHASKARA(a, b, c)   Resolve ax² + bx + c = 0 passo a passo (Δ, x₁ e x₂).
                      Trata os 3 casos: duas raízes, raiz dupla e Δ < 0.
  FATORIAL(n)         Calcula n! mostrando cada multiplicação.
  GRAFICO(a, b, c)    Calcula o vértice, as raízes e 61 pontos da parábola.
                      A NOX só calcula; quem desenha é a tela.
  POTENCIA(base, exp) Calcula base elevada ao expoente.
  RAIZ(n)             Raiz quadrada (não aceita número negativo).

  DESAFIO(a, b, c)    Sorteia uma pergunta (Δ, x₁ ou x₂) para o modo jogo.
  CONFERIR(a,b,c,tipo,resposta)  Confere a resposta do aluno: devolve as casas
                      que ele ganha (0 se errou, com uma dica).

Exemplos:
  BHASKARA(1, -3, 2)
  FATORIAL(5)
  GRAFICO(1, -3, 2)

Os erros são avisados antes de calcular, por exemplo:
  BHASKARA(1, 2)   ->  esperava 3 argumentos, mas recebeu 2
  BHASKARA(0, 2, 1) ->  não é uma equação do segundo grau (a não pode ser zero)

COMO A NOX FUNCIONA POR DENTRO
------------------------------
  Texto digitado
    -> Léxico (lexer.py)        separa os símbolos
    -> Sintático (parser.py)    monta a árvore da expressão (ast_nodes.py)
    -> Semântico (semantic.py)  confere funções, argumentos e tipos
    -> TAC (tac.py)             passos intermediários do cálculo
    -> Interpretador            (interpreter.py) executa chamando funcoes.py

No terminal, a NOX mostra todas essas etapas. Na tela, o aluno vê só as etapas
da matemática (a Etapa 5 - Resolução).

COMO USAR
---------
Pelo terminal, dentro da pasta .vscode:
  python main.py                  abre o modo interativo (digite 'sair' para fechar)
  python main.py arquivo.nox      executa um arquivo .nox, uma linha por comando
  python tests.py                 roda os testes automáticos

Pela tela (frontend):
  O arquivo frontend/index.html é a interface. Ela tem duas abas, Bhaskara e
  Fatorial. O aluno digita os valores, clica em Resolver e usa o botão Avançar
  para ver cada etapa. Na Bhaskara, a última casa mostra a resposta e o gráfico.
  A tela chama a NOX por trás; ela só mostra o que a NOX devolve.

COMO GERAR O INSTALADOR
-----------------------
Usando o Construtor de Linguagens do professor:
  Nome: NOX
  Pasta do projeto: a pasta que contém .vscode e frontend
  Frontend: frontend
  Arquivo principal: .vscode\main.py
  Tipo: python_script
  Extensão: .nox
Depois: Validar arquivos, Testar aplicação e Gerar .EXE + instalador.
O instalador fica em saida\instaladores\Instalador_NOX.exe.

ESTRUTURA
---------
  .vscode/
    main.py         entrada da NOX (modo interativo e leitura de .nox)
    tokens.py       tipos de símbolos
    lexer.py        analisador léxico
    parser.py       analisador sintático
    ast_nodes.py    nós da árvore
    semantic.py     análise semântica
    tac.py          código de três endereços
    interpreter.py  interpretador
    funcoes.py      funções da NOX (POTENCIA, RAIZ, BHASKARA, FATORIAL, GRAFICO)
    tests.py        testes automáticos
  frontend/
    index.html      interface (abas, tabuleiro de etapas e gráfico)

PRÓXIMOS PASSOS (ideias)
------------------------
  Modo interativo / jogo: o sistema sorteia uma rodada, mostra o caminho até
  certa etapa e o aluno completa a seguinte. A NOX confere a resposta e o
  tabuleiro avança. Seria feito com funções novas na NOX (por exemplo, para
  gerar o desafio e conferir a resposta), e a tela apenas mostraria o resultado.