# SENS Catálogo 2.18 — Gravador Web R02 / BUFFER-R02

Versão de teste publicada em 10/12/2026. Usa a base do Gravador Web R01 de 08/12/2026, mantendo o catálogo completo e os firmwares do Supervisório R5 e R4.

A publicação original de referência permanece em https://github.com/rostermann67/SENS-INSTALLER-CATALOGO2_18 . Esta correção está sendo validada no T8100 antes de uma adoção mais ampla.

## Atualizar o T8100

1. Abra este gravador em Chrome/Edge com Web Serial e confira **Gravador Web R02 / Recuperação do buffer** no cabeçalho.
2. Na Etapa 2, use **ATUALIZAR — PRESERVAR DADOS**, do firmware normal.
3. Mantenha **Erase device desmarcado**. Não use DO ZERO, RECUPERAR BOOT ou reset de identidade para tratar buffer cheio.
4. Reinicie e acompanhe `BUFFER RECUPERACAO` e a quantidade de pendentes no monitor.

Se a identidade, a URL, o Wi-Fi e os sensores continuam corretos, a atualização não exige regravar a Etapa 3. O pacote grava uma aplicação nova mantendo NVS e LittleFS. Os binários novos ficam em `firmware-buffer-r02/`, com manifestos novos para evitar cache de versões anteriores.

## Perfis mantidos

- **Normal M79:** catálogo e Supervisório R4, com a Saída 1 em GPIO26, condicionada ao vínculo, regra e disponibilidade do pino.
- **R5 ativo alto / baixo:** quatro relés em GPIO26, GPIO25, GPIO27 e GPIO14; informes das quatro saídas em lote. Requer receptor R01.6 ou posterior, como a publicação original.
- **R4 ativo alto / baixo:** os mesmos quatro GPIOs, com informes individuais e HTTPS coordenado.
- **Diagnóstico de aquisição:** catálogo sem Supervisório, também com correção do buffer. Não controla relés.

O pino indisponível por conflito com sensor continua sendo recusado. Um perfil de relés ativo alto não equivale ao ativo baixo: escolha o correspondente ao módulo usado.

## Correção

A fila cheia não bloqueia mais a sua própria recuperação. O firmware tenta drenar até quatro lotes históricos por ciclo, respeitando o orçamento de tempo existente, **antes de fechar uma nova janela de medição e fora do bloqueio de aquisição**. Isso mantém a aquisição concorrente e a lógica de controle do Supervisório.

A confirmação de vazão/volume continua ocorrendo após preservar o pacote. A correção não usa o envio direto de uma janela não preservada da entrega anterior Rev.03S: foi adaptada à aquisição e às janelas da base atual. Se ainda não couber um pacote novo, informa `NAO PRESERVADO` e volta a tentar recuperar o histórico no próximo ciclo.

ACKs são registrados em um pequeno journal, permitindo avançar na fila sem exigir espaço imediato para uma segunda cópia de quase 1,2 MB. A compactação só troca o arquivo depois de verificar a cópia; a fila original é mantida se houver falha. A montagem não formata uma partição que contém dados; inicialização automática só é permitida se toda a partição estiver apagada.

Não há descarte automático dos registros antigos. Sem comunicação e sem espaço, novas medições podem deixar de ser preservadas, o que aparece no monitor. Um buffer finito não evita perdas em uma interrupção indefinida. A correção também não recria horários de registros antigos com `timestamp=null`/NTP não sincronizado.

## Verificação

As seis variantes foram compiladas para ESP32 clássico de 4 MB, DIO 80 MHz, `no_ota`, com Arduino ESP32 3.3.12. Foram conferidos tabela de partições, GPIOs nos ELFs, polaridades dos relés, fontes efetivamente compiladas, recuperação de fila cheia, falhas locais, persistência de ACK, validador rigoroso do protocolo atual e abertura da interface no Chromium.

Não houve gravação USB em ESP32 físico nem acionamento de relés nesta validação. O teste em bancada continua necessário. Não retorne a um firmware que ignora o journal enquanto houver recuperação pendente.
