# Monitor de gás com ESP32 e MQ-2

[English](README.en.md) · [Sketch SensorDeGas.ino](SensorDeGas.ino)

Este projeto de eletrônica mostra como uma leitura analógica é transformada em uma mensagem no LCD e em uma saída digital para o buzzer. O Monitor Serial exibe o número usado na decisão.

> **Protótipo educacional.** As palavras do visor são rótulos definidos no programa. O valor bruto do ADC não mede concentração em ppm e a mensagem “MUITO BOM” não comprova que o ar está seguro. Não use o protótipo como detector de vazamento, incêndio ou exposição.

## Da leitura ao alerta

```mermaid
flowchart TD
    A["MQ-2 · saída analógica"] --> B["GPIO 34 · leitura ADC"]
    B --> C["Monitor Serial"]
    B --> D["Comparação por faixas"]
    D --> E["LCD 16×2"]
    D --> F["Buzzer · GPIO 5"]
```

| Leitura bruta | Texto do LCD | Buzzer |
| --- | --- | --- |
| Até 1500 | MUITO BOM | Desligado |
| 1501 a 2200 | BOM | Desligado |
| 2201 a 2700 | RUIM | Desligado |
| A partir de 2701 | PERIGO! | Ligado |

### O que muda no limite?

A comparação usa “maior que”. Assim, em 2700 o buzzer continua desligado. O primeiro inteiro que o aciona é 2701.

| Exemplos simulados | Resultado pela lógica do sketch |
| --- | --- |
| 1500 → 1501 | MUITO BOM → BOM |
| 2200 → 2201 | BOM → RUIM |
| 2700 → 2701 | RUIM → PERIGO! e acionamento do buzzer |
| 2701 → 2700 | O buzzer volta a desligar na leitura seguinte |

Esses exemplos são uma análise do programa, sem exposição a gases. Não há histerese. Leituras próximas de 2700 podem alternar o estado do buzzer a cada ciclo.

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
- [ ] Simular valores próximos aos limites e avaliar uma faixa de histerese.
- [ ] Avaliar a atualização do LCD apenas quando o texto mudar.
- [ ] Usar dados fictícios para comparar em Python o valor bruto e o rótulo calculado.
