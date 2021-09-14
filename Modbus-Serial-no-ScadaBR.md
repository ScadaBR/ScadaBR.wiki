## O protocolo Modbus Serial nas diferentes versões do ScadaBR

O protocolo Modbus é um protocolo industrial amplamente utilizado para comunicação entre dispositivos. O ScadaBR tem suporte a comunicação Modbus via interface Serial ou TCP/IP. **Na versão 1.1CE do ScadaBR, a comunicação por Modbus Serial não era funcional (estava "quebrada")**. Com o lançamento da versão 1.2, a comunicação por Modbus Serial foi corrigida.

## Novidades na comunicação Modbus no ScadaBR 1.2
- Os problemas na comunicação Modbus Serial foram corrigidos
- A biblioteca padrão para a comunicação serial foi alterada. O ScadaBR agora usa a biblioteca NRJavaSerial, que é retrocompatível com a antiga RXTX e elimina o (complicado) processo de ter de instalar manualmente as bibliotecas nativas para cada Sistema Operacional
- O ScadaBR agora fechará a porta serial quando a comunicação Modbus for perdida, e tentará reconectar-se automaticamente ao dispositivo Modbus Serial

## Alterações importantes na comunicação Modbus
- O tipo de dados "Float de 4 bytes trocados invertidos" foi removido da comunicação Modbus (tanto Serial como TCP/IP) do ScadaBR. Este tipo de dados já não funcionava na versão 1.1CE, e foi removido na versão 1.2 para evitar transtornos desnecessários