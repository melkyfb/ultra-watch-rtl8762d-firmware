# Ultra Watch RTL8762D Firmware

Firmware do zero, de longo prazo e sem pressa, para um smartwatch genérico
vendido como **Ultra Watch** (clone visual do Apple Watch Ultra), pareado pelo
app **MActive Pro**.

> **Estado atual: identificação e engenharia reversa. Nenhum firmware
> funcional ainda. Não grave nada no relógio a partir deste repositório.**

## Identificação observada

Dados lidos na tela "Sobre" de uma unidade:

| Campo | Valor observado |
|---|---|
| Nome | Ultra Watch |
| Endereço Bluetooth | `22:06:15:FB:CA:43` |
| Firmware | `NJY N3H 155` |
| UI | `U0UU 34` |
| App companheiro | MActive Pro |
| Formato | Idêntico ao Apple Watch Ultra (caixa quadrada, coroa, botão lateral) |
| Música | Só controla a música do celular; sem música/ebook local |
| Chamadas/áudio | Chamada e áudio por Bluetooth, transmitidos pelo celular |

## Hipótese de plataforma (não confirmada)

A ausência de música local aponta para a família **Microwear Ultra Max /
W69 Ultra Max**, cujo SoC relatado em listagens públicas é o
**Realtek RTL8762D**:

- ARM Cortex-M4, ~90 MHz (valor de listagem, a confirmar)
- ~192 KB de RAM e ~128 MB de flash (valores de listagem, a confirmar)
- Bluetooth LE + áudio Bluetooth clássico para chamadas

A alternativa da mesma família visual é o JieLi JL7012F6, usado em modelos
com ~1 GB de armazenamento e música/ebook local. Como esta unidade não tem
música local, JL7012 é considerado improvável, mas **só a abertura do
relógio e a leitura do chip confirmam**.

### Incertezas abertas

- [ ] SoC real (RTL8762D é hipótese, não fato)
- [ ] Tamanho e modelo da flash externa (se houver)
- [ ] Controlador e resolução reais do display
- [ ] Sensor de frequência cardíaca, acelerômetro e demais periféricos
- [ ] Pinagem de debug (SWD/UART) — **nenhuma pinagem está confirmada**
- [ ] Formato do pacote de OTA do MActive Pro e se há assinatura
- [ ] Se o bootloader aceita imagem sem assinatura do fabricante

Nenhum dado deste repositório deve ser tratado como pinagem ou especificação
confirmada até ser medido na placa e registrado em `hardware/`.

## Plano de engenharia reversa

1. **Documentar sem abrir**: fotos frente/verso/caixa, telas, comportamento
   do app, captura BLE (serviços/características GATT) com scanner.
2. **Capturar OTA oficial**: se o MActive Pro oferecer atualização, capturar
   o pacote, guardar hash e analisar o formato antes de qualquer escrita.
3. **Abrir uma unidade** (há duas; uma fica intacta como referência):
   fotografar placa, ler marcações dos chips, mapear test points.
4. **Dump da flash**: ler a memória externa (se houver) com programador
   SPI, ou via interface de debug se acessível. Guardar dump com hash,
   fora do Git se contiver firmware do fabricante.
5. **Analisar o dump**: strings, vetores de interrupção Cortex-M, endereços
   de carga, particionamento, bootloader.
6. **Provar escrita reversível**: só depois do dump completo e de um caminho
   de restauração testado, gravar imagem mínima (ex.: piscar LED/vibrar).
7. **Firmware próprio incremental**: relógio → display → botões/coroa →
   BLE → sensores → chamadas.

## Hardware

Ver `hardware/README.md`. Resumo: nada confirmado além da identificação
acima. Fotos, medições e mapa de test points entram ali conforme forem
feitos, sempre marcando o que é medição e o que é hipótese.

## Dump da flash

Ver `docs/flash-dump.md`. Regra do projeto: **dump completo e restauração
provada antes de qualquer escrita**. Dumps do firmware original não são
publicados neste repositório (direitos do fabricante); publica-se o método,
os hashes e as conclusões.

## Toolchain (alvo)

Para RTL8762D (ARM Cortex-M4), a toolchain planejada é:

- `arm-none-eabi-gcc` (GCC ARM Embedded) ou LLVM/Clang para `thumbv7em`
- Linker script próprio a partir do mapa de memória descoberto no dump
- OpenOCD / probe SWD (ex.: ST-Link, J-Link, CMSIS-DAP) **se** os pinos SWD
  forem encontrados e acessíveis
- Programador SPI (ex.: CH341A + flashrom) para flash externa, se houver
- Python para ferramentas de análise e empacotamento em `tools/`

SDK oficial da Realtek para RTL8762D não é público de forma aberta; por
isso o caminho é bare-metal/registradores a partir de datasheets públicos
da família RTL8762 e do que o dump revelar. Isso é trabalho de meses.

## Roadmap

- [ ] Fase 0 — Identificação externa completa (fotos, GATT, app)
- [ ] Fase 1 — Abertura e identificação dos chips
- [ ] Fase 2 — Dump completo da flash + análise
- [ ] Fase 3 — Caminho de restauração provado
- [ ] Fase 4 — Imagem mínima própria (boot + sinal de vida)
- [ ] Fase 5 — Display e entrada (botões, coroa, toque)
- [ ] Fase 6 — BLE (anúncio, GATT, hora/notificações)
- [ ] Fase 7 — Sensores (acelerômetro, frequência cardíaca)
- [ ] Fase 8 — Áudio/chamadas e energia (meta distante)

Sem prazos. O projeto avança quando houver tempo, e cada fase só começa
com a anterior registrada.

## Segurança e risco de brick

- Abrir o relógio quebra vedação e garantia; bateria de lítio exige cuidado
  (não furar, não curto-circuitar, não soldar perto dela).
- Gravar firmware errado pode **brick**ar a unidade de forma irreversível,
  principalmente se o bootloader for sobrescrito.
- Mantenha uma unidade intacta como referência e fonte de dump limpo.
- Nunca grave sem dump completo verificado (hash conferido, leitura
  repetida idêntica).
- Tensões de debug/programação: confirmar nível lógico antes de conectar
  qualquer probe; não assumir 3,3 V sem medir.
- Este projeto é para hardware próprio, estudo e interoperabilidade.
  Não redistribua firmware do fabricante.

## Estrutura do repositório

```text
docs/       identificação, plano reverso, dump, notas de análise
firmware/   código do firmware próprio (vazio até a Fase 4)
tools/      scripts de análise, captura e empacotamento
hardware/   fotos, medições, mapa de placa e test points
```

## Licença

MIT para o código e a documentação originais deste repositório (ver
`LICENSE`). Marcas, firmware e materiais de terceiros pertencem aos seus
donos e não são redistribuídos aqui.
