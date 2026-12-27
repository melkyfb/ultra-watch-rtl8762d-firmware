# Firmware

Vazio até a Fase 4 do roadmap (imagem mínima própria), que só começa
depois de dump completo e restauração provada.

Toolchain alvo: `arm-none-eabi-gcc` para ARM Cortex-M4 (`thumbv7em`),
linker script a partir do mapa de memória descoberto na análise do dump.
Sem SDK oficial aberto da Realtek, o caminho planejado é bare-metal a
partir de datasheets públicos da família RTL8762 e do comportamento
observado no firmware original.
