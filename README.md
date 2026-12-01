# Controle de Impressora Térmica Elgin (i8 / i9) em Java 
Trabalho de Lógica de Programação. Um programa de console em Java, 
todo no arquivo `Main.java`, que pede login, mostra um menu e 
controla uma impressora térmica Elgin: imprime texto, QR Code, 
código de barras e cupons SAT, abre a gaveta, apita e avança o 
papel. 
## O que o programa faz - Pede **usuário e senha** (até 3 tentativas, mostrando quantas 
restam). - Mostra um **menu** que se repete até o usuário escolher `0` 
(sair). - Se a conexão com a impressora estiver **fechada**, nenhuma opção 
de impressão faz perguntas: o programa avisa e volta ao menu. - Confere o **retorno de cada comando** da impressora e mostra 
mensagem de sucesso ou de erro com o código. - Não quebra se digitarem letras onde se espera um número. 
## Como executar 
1. Ligue a impressora e conecte o cabo USB. 
2. Abra a pasta do projeto no IntelliJ (`File → Open`). 
3. Configure um JDK 11 ou mais novo (`File → Project Structure → 
Project → SDK`). 
4. Adicione o JNA: `File → Project Structure → Libraries → + → Java` 
e escolha `libs Java/jna-5.15.0.jar`. 
5. Confira se `E1_Impressora01.dll` está na raiz do projeto, ao lado 
do `Main.java`. Use a versão de 32 bits (pasta `DLL 32 bits (x86)`) 
apenas se o seu Java for de 32 bits (`java -version`). 
6. Em `Run → Edit Configurations`, deixe o **Working directory** 
apontando para a pasta do projeto. 
7. Execute a classe `Main`. 
Valores de teste da conexão (já são o padrão do programa): tipo `1` 
(USB), modelo `i9` (ou `i8`), conexão `USB`, parâmetro `0`. 
## Login de teste 
| Usuário | Senha | 
|---------|-------| 
| admin   | 1234  | 
## Opções do menu 
| Opção | O que faz | 
|-------|-----------| 
| 1  | Configurar conexão (tipo, modelo, porta e parâmetro) | 
| 2  | Abrir conexão com a impressora | 
| 3  | Fechar conexão | 
| 4  | Imprimir texto (com número de cópias) | 
| 5  | Imprimir QR Code | 
| 6  | Imprimir código de barras (CODE 128) | 
| 7  | Imprimir XML SAT (`XMLSAT.xml`) | 
| 8  | Imprimir XML de cancelamento SAT (`CANC_SAT.xml`) | 
| 9  | Abrir gaveta de dinheiro | 
| 10 | Sinal sonoro (bips) | 
| 11 | Avançar papel (extra) | 
| 12 | Status da impressora (extra) | 
| 0  | Sair (fecha a conexão e encerra) | 
## Estrutura do projeto 
``` 
Main.java                 
E1_Impressora01.dll       
DLL 32 bits (x86)/        
programa completo 
biblioteca da Elgin (64 bits) 
mesma DLL em 32 bits 
libs Java/jna-5.15.0.jar  ponte entre o Java e a DLL 
XMLSAT.xml, CANC_SAT.xml  XMLs de teste 
``` 
## Autores - Nome do grupo: Grupo BPM - Integrantes: Breno Antunes, Pedro Antunes e Matteus Ramos
