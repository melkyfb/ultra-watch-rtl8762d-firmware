# Dump da flash

Regra: dump completo e restauração provada antes de qualquer escrita.

## Caminhos possíveis (a escolher após abertura)

1. **Flash SPI externa**: identificar o chip, ler com programador SPI
   (ex.: CH341A + flashrom), preferencialmente com o chip dessoldado ou
   com alimentação controlada da placa. Ler duas vezes e comparar hash.
2. **Interface de debug (SWD/UART)**: se test points forem identificados
   por medição, tentar leitura de memória via probe. Pinagem não é
   conhecida; não conectar por chute.
3. **Pacote OTA oficial**: capturar atualização do MActive Pro, se houver,
   e analisar formato/assinatura. Não é substituto do dump da unidade.

## Registro de cada dump

- Data, unidade (A/B), método, ferramenta e versão
- SHA-256 do arquivo
- Tamanho lido e tamanho esperado do chip
- Resultado da leitura repetida (idêntica ou não)

Dumps do firmware do fabricante ficam fora do Git. Aqui entram método,
hashes e conclusões da análise.
