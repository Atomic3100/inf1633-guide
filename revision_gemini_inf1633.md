# Fiche de Révision INF1633 — Projet Intégrateur (FRDM-KL28Z)

> **Instruction pour Gemini (mode révision orale) :**
> Tu es un professeur bienveillant d'INF1633 (systèmes embarqués en C, UQO). Je prépare mon examen / ma présentation orale sur mon projet de mini station environnementale connectée (FRDM-KL28Z + RTC + BMP280 + XBee + FreeRTOS).
> Utilise les informations ci-dessous pour me poser des questions courtes, une ou deux à la fois, corriger mes réponses avec des analogies simples, et vérifier que je comprends chaque fichier et chaque branchement. Ne rajoute rien hors du cahier des charges.

---

## 1. Vue d'ensemble du projet
- **Carte** : NXP **FRDM-KL28Z** (microcontrôleur `MKL28Z512VLL7`, ARM Cortex-M0+ sans FPU, 512 Ko Flash, 128 Ko SRAM, CPU à `96 MHz`).
- **But** : Mini station environnementale connectée sous **FreeRTOS** :
  - **TD1** : Initialisation carte, horloges (`96 MHz`, `FIRC 48 MHz`, `32,768 kHz`), console USB OpenSDA (`LPUART0`, `115200 8-N-1`), LED rouge (`PTE29`), gestion d'erreur fatale (`APP_Fatal`).
  - **TD2** : Horloge matérielle interne **RTC** (`32,768 kHz`, driver `fsl_rtc`) pour l'horodatage `[HH:MM:SS]`.
  - **TD3** : Capteur de température **BMP280** sur bus **I²C** (`LPI2C1`, `100 kHz`, adresse `0x76` avec `SDO=GND`, Chip ID `0x58`).
  - **TD4** : Transmission radio **XBee** en mode transparent (`AP=0`, `CH=B`, `ID=37`, `BD=115200`) sur **`LPUART2`** (`D11/PTD2=RX`, `D12/PTD3=TX`).
  - **TD5** : **FreeRTOS** avec exactement **2 tâches applicatives** (`Task_LED` toutes les `500 ms` + `Task_Mesure` toutes les `5 s`) + tâche noyau **`IDLE`**. Aucun mutex, aucune queue, aucun sémaphore requis car seule `Task_Mesure` accède à la RTC, au BMP280, à `PRINTF` et à `LPUART2`.

---

## 2. Organisation des fichiers (`Projet C/source/`)
- **`chef_projet.c`** : `main()` (initialise TD1 → TD2 → TD3 → TD4 une seule fois, puis crée `Task_LED` et `Task_Mesure` et lance `vTaskStartScheduler()`) + code des 2 tâches.
- **`td1_outil.h`** : Boîte à outils matérielle commune :
  - `APP_InitBoard()` : `BOARD_InitBootPins()` (active `PTB16/PTB17` pour le câble USB OpenSDA), `BOARD_InitBootClocks()` (`96 MHz` + `48 MHz` + `32,768 kHz`), `BOARD_InitBootPeripherals()` (vide car on configure nos périphériques en C), `BOARD_InitDebugConsole()` (`PRINTF` sur `LPUART0`).
  - `APP_InitRedLED()` : 1) `CLOCK_EnableClock(kCLOCK_PortE)` (allume le « disjoncteur » du Port E, sinon HardFault), 2) `PORT_SetPinMux(..., kPORT_MuxAsGpio)` (rôle GPIO), 3) `LED_RED_INIT(LOGIC_LED_OFF)` (sortie éteinte au démarrage).
  - `APP_Fatal(msg)` : affiche `ERREUR : ...` puis boucle infinie vide `for (;;)` pour figer la carte en état sûr (en embarqué, il n'y a pas d'OS Windows où retourner).
- **`td1_interface.h` / `td1_cuisine.c`** : Séparation interface (`.h` = le menu) / implémentation (`.c` = la cuisine) avec `AfficherSeparateur()`.
- **`td2_config.h` / `td2_rtc_interface.h` / `td2_rtc_cuisine.c`** :
  - `RTC_App_Init()` : `RTC_GetDefaultConfig` (options usine du driver NXP) → `RTC_Init` → `RTC_SetClockSource` → `RTC_StopTimer` (obligatoire avant d'écrire une heure) → `RTC_SetDatetime` (vérifie la validité : `hour < 24`, sinon erreur) → `RTC_StartTimer`.
  - `RTC_App_GetTime(&date)` : lit l'heure **sans jamais arrêter le compteur**. On passe `&date` (l'adresse en RAM) à un pointeur `rtc_datetime_t *date` pour modifier la vraie variable et pas une photocopie.
  - Affichage `/ 10U` et `% 10U` : force toujours 2 chiffres (`00:01:09`) même si `PRINTF` ne gère pas `%02u`.
- **`td3_bmp280_interface.h` / `td3_bmp280_cuisine.c`** :
  - `BMP280_InitBusI2C1()` : allume Port C, met `A5/PTC1` (`SCL`) et `A4/PTC2` (`SDA`) en `ALT2` avec **`kPORT_OpenDrainEnable`** (personne ne pousse `3,3 V`, évite les courts-circuits) + **`kPORT_PullUp`** (ressort interne vers `3,3 V`), horloge `FIRC Async 48 MHz`, vitesse **`100 kHz`**.
  - `BMP280_Init()` : vérifie Chip ID `0xD0 == 0x58`, attend la fin de copie NVM interne (bit 0 de `0xF3 == 0`, timeout borné `20 ms`), lit les 6 octets de calibration d'usine `dig_T1..T3` (`0x88..0x8D`).
  - `BMP280_ReadTemperatureCentiC(LPI2C1, &centiC)` : écrit `0x21` dans `0xF4` (mode *Forced* = 1 mesure puis sommeil), attend `10 ms` + polling borné du bit 3 (`measuring`) de `0xF3`, lit 3 octets (`0xFA..0xFC`) → mot brut 20 bits `adcT` → formule Bosch en **entiers 64 bits** (pas de `float` car Cortex-M0+ sans FPU) → résultat en centièmes de °C (ex. `2435` = `24,35 °C`). En cas d'erreur, `*centiC` n'est pas modifié.
  - `BMP280_DelayMs()` : remplace `SDK_DelayAtLeastUs` (absent du SDK 2.5.0), calibré sur `CLOCK_GetCoreSysClkFreq()`.
- **`td4_config.h` / `td4_xbee_interface.h` / `td4_xbee_cuisine.c`** :
  - `XBEE_UART_Init()` : Port D, `D11/PTD2` (`RX` ← `DOUT`) et `D12/PTD3` (`TX` → `DIN`) en `ALT3`, horloge `FIRC Async 48 MHz`, **`LPUART2`** à `115200 8-N-1` (le MKL28Z a des `LPUART`, pas d'`UART` classique).
  - `XBEE_UART_SendString(trame)` : appelle `LPUART_WriteBlocking(LPUART2, ...)` pour remettre la trame à XBee A. La fin de cet appel prouve la remise locale ; la livraison radio se vérifie dans XCTU sur XBee B.
- **`td5_config.h` & `FreeRTOSConfig.h`** :
  - `TD5_PERIODE_LED_MS = 500U`, `TD5_PERIODE_MESURE_MS = 5000U`, `TD5_STACK_LED = 256U` (1024 octets), `TD5_STACK_MESURE = 384U` (1536 octets), `TD5_TASK_PRIORITY = 1U`.
  - `configUSE_TIMERS = 0` pour que `RTOS → FreeRTOS → Task List` affiche uniquement `Task_LED`, `Task_Mesure` et `IDLE`.

---

## 3. Câblage réel (USB en HAUT sur la FRDM-KL28Z)
- **BMP280 (I²C1, adresse `0x76`)** :
  - `VCC` → `3.3V` (`J3 pin 8`)
  - `GND` → `GND` (`J3 pin 12 ou 14`)
  - `SCL` → `A5 / PTC1` (`J4 pin 12`, extérieur)
  - `SDA` → `A4 / PTC2` (`J4 pin 10`, extérieur)
  - `CSB` → `3.3V` (force mode I²C)
  - `SDO` → `GND` (fixe adresse `0x76`)
- **XBee A (LPUART2, mode transparent `AP=0`)** :
  - `VCC` → `3.3V` (partagé via breadboard)
  - `GND` → `GND`
  - `DOUT` (TX du XBee) → `D11 / PTD2` (`J2 pin 8`, RX de la FRDM)
  - `DIN` (RX du XBee) → `D12 / PTD3` (`J2 pin 10`, TX de la FRDM)
- **Réglages XCTU (sur XBee A et XBee B)** : `AP=0`, `CH=B`, `ID=37`, `BD=115200`, `DH/DL` croisés vers `SH/SL` de l'autre module, puis cliquer **Write**.

---

## 4. Robustesse (Exigence T-6) — Question classique d'oral
- **Capteur débranché au démarrage (`main()`)** : `LPI2C` retourne `status = 902` (`kStatus_LPI2C_Nak`) → `main()` affiche le code + lance le scan I²C + appelle `APP_Fatal()` → **l'ordonnanceur FreeRTOS ne démarre PAS**.
- **Capteur débranché en plein vol (`Task_Mesure`)** : la station continue de tourner (LED clignote, RTC avance), aucune fausse température n'est générée, la trame devient `[HH:MM:SS] #N ERR_BMP280=902`.
- **Heure RTC invalide (`TD2_START_HOUR = 30U`)** : `RTC_SetDatetime()` retourne `kStatus_InvalidArgument` → `APP_Fatal()` avant FreeRTOS.
