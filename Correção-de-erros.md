# Caso apareça o seguinte erro na parte de alteração de firmware do seu Arduino Uno:

![Erro1](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/1.jpeg)

- Verifique se ele está devidamente conectado ao computador e se o Arduino está no modo "DFU". 
- Desconectar e reconectar a placa tende a ajudar também (vale a pena avisar que ao desconectar e reconectar a placa ela sai o estado "DFU").
- Caso isso não resolva o problema, siga os seguintes passos:

### 1.Abra o gerenciador de dispositivos:
![Erro2](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/2.jpeg)

### 2. Atualiza o driver do dispositivo desconhecido (Que é o Arduino ainda não reconhecido pelo seu computador):
![Erro3](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/3.jpeg)

### 3. Escolha a opção de procurar software de driver no computador:
![Erro4](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/4.jpeg)

### 4. Ele então abrirá uma nova aba. Clique na opção de procurar:
![Erro5](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/5.jpeg)

### 5. Selecione o endereço: "C:\ProgramFiles(x86)\Atmel\Flip3.4.7\usb" e clique em avançar:
![Erro6](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/6.jpeg)

### 6. Quando abrir a janela de confirmação clique em "Instalar"
![Erro7](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CorrecaoDeErro/7.jpeg) 

### 7. O programa agora deve executar sem erros!
![CMDFirmware.png](https://raw.githubusercontent.com/BrinoOficial/ControleCapacitivo/master/Imagens/CMDFirmware.png)


# Caso os botões capacitivos estejam dando falsos positivos ou falsos negativos:

Para melhorar os resultados, os parâmetros "sensitivity" e "resolution" podem ser ajustados. Adicionar " 'USB.conectar(9600)' " na parte de " 'Configuracao()' ", caso você esteja programando em Br.ino, ou " 'Serial.begin(9600)' " na parte de " 'setup()' ", caso esteja programando em Arduino, e alguns " 'USB.enviarln' " ou " 'Serial.println' " podem ajudar a ler os valores que estão sendo lidos. 
Um exemplo de comando para fazer isso seria:
- `USB.enviarln(cs[0].capacitiveSensor(resolution);` em Br.ino ou
- `Serial.println(cs[0].capacitiveSensor(resolution);` em Arduino


[Voltar para a página inicial](https://github.com/BrinoOficial/ControleCapacitivo/wiki)