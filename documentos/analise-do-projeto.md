# Análise do projeto elétrico e pneumático

Pontos encontrados na revisão dos esquemas (rev. 14 e rev. 27), da BOM pneumática e do manual do controlador HIWIN RC4. O nível de certeza de cada item está indicado.

## Resolvidos na revisão 27

- Fios 9/10 e 11/12 duplicados no diagrama de força: o DJ-04 foi retirado, o DJ-03 alimenta tomadas, esteiras e drivers, e o DJ-05 alimenta a fonte.
- ENBL do robô passou a ser ligado (pino 5 ← Y0.11). DI COM (16) e DO COM (30) aparecem no desenho.
- Esteiras com controlador WS-L foram substituídas pelos relés R7/R8 com capacitor.

## Pendentes

| # | Folha | Ponto | Certeza |
|---|---|---|---|
| 1 | 20 | FI COM (pino 1) em +24 V deixa as entradas do robô em NPN, mas o AS228**P** tem saídas PNP. Para START/HOLD/STOP/ENBL funcionarem, o FI COM deveria ir a 0 V (manual RC4, cap. 3.3). | Média-alta |
| 2 | 20 | Pinos 31–34 rotulados "DO1–DO4 ROBO", mas são DI9–DI12 (entradas). DO1/DO2 são 28/29 e DO3/DO4 são 39/40. | Alta |
| 3 | 20 / 24 | Números de fio divergem: 61–64 usados para DI3/DI4 e COM DO/DO na folha 20, e para RUN/HELD/FAULT/READY na folha 24. DI1/DI2 são 91/92 na folha 20 e 317/318 na folha 24. | Alta |
| 4 | 20 | FO COM (pino 15) precisa ir a +24 V para as saídas do robô entregarem PNP às entradas do CLP (S/S em 0 V). O fio "90" tem potencial indefinido. | Média |
| 5 | 21 | E-stop: fio 354 aparece duas vezes. Pela folha 24 e folha 8, o correto é 350/352 (canal A) e 354/356 (canal B). | Alta |
| 6 | 16 | Sensores B1–B4 são NPN e A1–A4 são PNP. Com S/S em 0 V só os PNP funcionam. Nenhum dos oito tem endereço X. | Alta |
| 7 | 9 / 10 / 14 | Muting das cortinas Omron F3SG-SRA comandado pelas saídas Y100/Y101 e Y200/Y201 do CLP. Normalmente o muting deve vir de sensores independentes. Confirmar se R3–R6 são relés de segurança com contatos guiados. | Média |
| 8 | 18 | EMG (pino 39) dos drivers Invt DA180A sem ligação; não aparece como os servos param na emergência. Rede CANopen sem ligação ao CAN do AS228 e sem terminação. | Média |
| 9 | 26 | Sensores e válvulas alimentados pelos barramentos 7/8, que na folha 4 são 220 VAC do DJ-02. Provavelmente deveria ser +/− 24 VDC. **Conferir no painel antes de energizar.** | Alta (no desenho) |
| 10 | 8 | Contatos sem identificação do relé; "EMREG. CLP" parece duplicar o sinal X0 já vindo do SRB301. | Média |
| 11 | 2 | Datas de revisão/aprovação em 2023, anteriores à data do desenho (2026). Capa diz 2,28 kW e "2P+T"; dados do projeto dizem 2,25 kW e "2F+T"; a folha 4 mostra L/N (F+N+T). | Alta |
| 12 | 3 | Sumário da rev. 27 lista só até a folha 22. | Alta |

## Pneumática e BOM

- Regulador ARM10-08G: 4 × 259,42 = 1.037,68, mas a planilha mostra 1.297,10 (preço de 5). Total correto: R$ 29.078,20 (R$ 37.801,66 com reajuste de 30%).
- A folha 27 mostra 2 cilindros com válvulas de duplo solenoide; a BOM tem 16 válvulas SY5120 de simples solenoide, 4 cilindros e 32 sensores M9BZ.
- A folha 27 não mostra válvula de bloqueio, filtro-regulador, partida suave, manifolds nem reguladores.
- BOM: conexões de 8 mm sem tubo de 8 mm; conexões de 4 mm sem tubo de 4 mm (o "06 × 04" é Ø6 externo); tubo de 12 mm sem conexão de 12 mm.
- Descrição do manifold diz rosca 1/8 para P/E, mas bujões, silenciadores e conexões são 1/4.

## Conferido como correto

- E-stop do RC4 em contato seco, dois canais (exigência do manual).
- Disjuntor C10A para o RC4 (6 A, 1,65 kVA).
- Condutor de 2,5 mm² atende o mínimo de 14 AWG para o aterramento.
