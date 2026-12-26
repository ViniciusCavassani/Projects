<h1 align="center">Monitor analógico com ESP32 e MQ-2</h1>

<p align="center">Uma leitura bruta do sensor determina a mensagem do LCD e o estado do buzzer.</p>

<p align="center"><a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="SensorDeGas.ino">Abrir sketch</a> &nbsp;·&nbsp; <a href="#faixas-do-programa">Faixas</a> &nbsp;·&nbsp; <a href="#montagem-e-execução">Montagem</a></p>

<p align="center"><code>ESP32</code> &nbsp; <code>ADC</code> &nbsp; <code>LCD 16×2</code> &nbsp; <code>I²C</code></p>

> **Protótipo educacional.** As palavras do visor são rótulos definidos no programa. O valor bruto do ADC não mede concentração em ppm e a mensagem “MUITO BOM” não comprova que o ar está seguro. Não use o protótipo como detector de vazamento, incêndio ou exposição.

## Por que um ponto muda o aviso?

O programa usa `valorGas > 2700`. Em 2700 o buzzer continua desligado. Em 2701 liga. Se a próxima leitura voltar a 2700, desliga outra vez. Essa alternância acontece porque o programa usa o mesmo limite nos dois sentidos.

![Exemplo simulado com leituras de 2700, 2701 e 2700. O GPIO 5 assume 0, 1 e 0.](assets/mq2.svg)

## Faixas do programa

| Leitura bruta | Texto do LCD | Buzzer |
| --- | --- | --- |
| Até 1500 | MUITO BOM | Desligado |
| 1501 a 2200 | BOM | Desligado |
| 2201 a 2700 | RUIM | Desligado |
| A partir de 2701 | PERIGO! | Ligado |

## Verificação por simulação

A simulação substituiu `analogRead` por uma sequência de 0 a 4095 e de volta de 4095 a 0. As **8.192 leituras simuladas** produziram o texto e a saída da tabela. O teste avalia a lógica de comparação. O sensor físico continua sem calibração documentada.

O sketch compilou para ESP32 Dev Module com Arduino-ESP32 2.0.17. A biblioteca LiquidCrystal I2C 1.1.2 gerou um aviso de compatibilidade por declarar a arquitetura AVR. Falta verificar o visor na montagem.

<details>
<summary>Ver fluxo do sinal e exemplos nos demais limites</summary>

```mermaid
flowchart TD
    A["MQ-2 · saída analógica"] --> B["GPIO 34 · leitura ADC"]
    B --> C["Monitor Serial"]
    B --> D["Comparação por faixas"]
    D --> E["LCD 16×2"]
    D --> F["Buzzer · GPIO 5"]
```

| Exemplos simulados | Resultado pela lógica do sketch |
| --- | --- |
| 1500 → 1501 | MUITO BOM → BOM |
| 2200 → 2201 | BOM → RUIM |
| 2700 → 2701 | RUIM → PERIGO! e acionamento do buzzer |
| 2701 → 2700 | O buzzer volta a desligar na leitura seguinte |

</details>

## Montagem e execução

| Sinal | GPIO |
| --- | ---: |
| Saída analógica do módulo MQ-2 | 34 |
| Buzzer | 5 |
| LCD I²C · SDA padrão do ESP32 Dev Module | 21 |
| LCD I²C · SCL padrão do ESP32 Dev Module | 22 |

Verifique a tensão máxima da saída analógica do módulo e sua compatibilidade com a entrada do ESP32 antes da conexão. A tabela descreve apenas os sinais.

1. Abra [SensorDeGas.ino](SensorDeGas.ino) na Arduino IDE. Se solicitado, crie a pasta local com o mesmo nome.
2. Selecione `ESP32 Dev Module` e instale a biblioteca `LiquidCrystal_I2C`. O endereço do visor usado no sketch é `0x27`.
3. Confira placa, porta e circuito antes de gravar. Abra o Monitor Serial em **9600 baud**.
4. Compare o número após `Leitura MQ-2` com a faixa do LCD. O programa aguarda um segundo entre ciclos e limpa o visor a cada atualização.

## Próximas experiências

- [ ] Registrar uma sequência de leituras com horário e condições do ambiente.
- [ ] Comparar a lógica atual com limites diferentes para ligar e desligar o buzzer (histerese).
- [ ] Avaliar a atualização do LCD apenas quando o texto mudar.
- [ ] Usar dados fictícios para comparar em Python o valor bruto e o rótulo calculado.

---

<p align="center"><a href="https://github.com/ViniciusCavassani">Vinicius Cavassani</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/estudos-python">Exercícios de Python</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/Projects/issues/new">Abrir issue</a></p>
