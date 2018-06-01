# Bem vindo a wiki do ControleCapacitivo.

## Sobre:
Um controle capacitivo para o Retropie utilizando o estilo do Gameboy Color. De modo geral, o Arduino é usado como um joystick que pode ser conectado ao computador por meio de sua porta USB. No caso, foi usado um emulador de GameBoy Color para jogar o título "Super Mario Bros". O mesmo projeto pode ser usado para outros jogos, tomando cuidado apenas para emular os controles corretos.

## Passos:
O Projeto pode ser montado seguindo os passos:
1. Montagem do circuito
2. Upload do código "ControleCapacitivo.brpp" ou "ControleCapacitivo.ino" para a placa alvo
3. Teste do controle 
4. Troca do firmware da placa
5. Conectar ao emulador
6. Se divertir!

## Componentes:
- 1 x Arduino Uno R3
- 1 x Cabo USB para Arduino Uno
- 6 x Resistor de 5MΩ
- 6 x Capacitores de Cerâmica 101
- 2 x Botões
- 1 x Fios e protoboard
- 6 x Batatas, legumes, metais (qualquer coisa para usar como sensor capacitivo)

## Passo a passo:
É recomendado que se faça o download do projeto para facilitar seu andamento!
### 1. Monte o circuito (Também disponível para o fritzing no arquivo ControleCapacitivo.fzz)

![ControleCapacitivo.png](https://github.com/BrinoOficial/ControleCapacitivo/blob/master/Imagens/ControleCapacitivo.png)
-ControleCapacitivo.png
![ControleCapacitivo_esquematico,png](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/ControleCapacitivo_Esquem%C3%A1tico.png)
-ControleCapacitivo_Esquemático.png

Obs.: Para ajustar a distância de detecção e a sensibilidade do sensor podem ser usados outros valores de resistores e de capacitores, os adotados no exemplo funcionaram como o esperado.

Aqui está o exemplo do circuito que montamos:
![CircuitoBrino.JPG](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CircuitoBrino.JPG)
-CircuitoBrino.JPG

### 2. Upload do código "ControleCapacitivo.brpp" ou "ControleCapacitivo.ino" para a placa alvo
Primeiramente, você deve adicionar a biblioteca "CapacitiveSensor", para isso siga os seguintes passos:
- Arduino:
Copie para a pasta "libraries" do Arduino, esta pasta fica por padrão do Windows localizada em: "C:\Program Files (x86)\Arduino\libraries" e no Linux em "Documentos/"

- Brino:
Copie o conteúdo da pasta bibliotecas para a pasta "Documentos/rascunhosBrino/bibliotecas". Caso ainda não possua uma pasta "bibliotecas" dentro de rascunhosBrino crie-a.

Conecte sua placa Arduino ao computador e envie o código para ela. Você pode optar pelo código em Arduino (disponível na pasta "Arduino") ou em Br.ino (disponível na pasta "Brino"), ambos possuem a mesma funcionalidade. Para isso, garanta que você possui o programa necessário para tal, no caso ou o [Arduino](https://www.arduino.cc/en/Main/Software) ou o [Br.ino](http://brino.cc/download). Vale a pena lembrar que o arquivo "UnoJoy.h" deve estar junto ao código principal. Para melhorar os resultados, os parâmetros "sensitivity" e "resolution" podem ser ajustados.

### 3. Teste do controle 
Para verificar se o controle está tendo o comportamento esperado, abra o arquivo "UnoJoyProcessingVisualizer.exe" na pasta "TestarControle". Esse teste pode ser efetuado apenas em sistemas Windows.
![TesteControlePrograma](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/testeControle.png)
-TesteControle.png

### 4. Troca do firmware da placa
Para que o Arduino possa ser utilizado como Joystick é necessário alterar seu firmware. Junto ao projeto estão os arquivos para a realizar a transferência de firmware do Arduino Uno para o do UnoJoy e vice versa
- Atenção, esse tutorial serve apenas para o Windows!
Para realizar a troca de firware pelo windows é necessário antes fazer download do programa FLIP desenvolvido pela ATMEL. O software pode ser baixado pelo link:
[https://www.microchip.com/developmenttools/ProductDetails.aspx?PartNO=FLIP](https://www.microchip.com/developmenttools/ProductDetails.aspx?PartNO=FLIP)

- Antes de prosseguir é necessário colocar o Arduino em modo "DFU".
Para fazer isso, basta fazer contato entre os dois pinos indicados na imagem com o Arduino conectado ao computador:

![ArduinoDFU.jpg](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/ArduinoDFU.JPG)

Após a instalação do programa execute o arquivo "TransformarEmJoystick.bat" para converter o firmware pro do Joystick.

- Caso o processo ocorra de forma correta esta mensagem deve aparece pra você:
![CMDFirmware.png](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CMDFirmware.png)
-CMDFirmware.png

- Caso apareça a seguinte mensagem de erro acesse [correção de erros](https://github.com/BrinoOficial/ControleCapacitivo/wiki/Corre%C3%A7%C3%A3o-de-erros)
![CorrecaoDeErro1](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/1.jpeg)

- Caso deseje desfazer a alterção execute o arquivo "TransformarEmArduino.bat" para converter o firware pro do Arduino.

### 5. Conectar ao emulador
Usando o cabo USB, conecte o seu Arduino ao emulador. Ele deve ser reconhecido como um Joystick normal de computador. Vale a pena lembrar que diversos emuladores permitem o mapeamento das teclas do controle.

### 6. Se divertir!
Agora basta usar seu incrível controle para jogar o jogo de sua escolha.

Aqui está como ficou o nosso controle montado:
![ControleCapacitivoBrino.jpg](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/ControleCapacitivoBrino.jpg)
-ControleCapacitivoBrino.jpg

![Funcionando.jpg](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/Funcionando.jpg)
-Funcionando.jpg