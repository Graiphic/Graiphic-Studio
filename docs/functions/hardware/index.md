# Hardware functions

[All functions](../index.md)

154 operations or editor elements; 21 palette folders. Open a page to inspect its exact connector, typing rules and execution limits.

## Operations and editor elements

| Entry | Purpose |
| --- | --- |
| [ADC Stream Status](jetson_orin/adc/status.md) | Lire l’état du flux du convertisseur externe |
| [ADC Stream Status](raspberry_pi/adc/status.md) | Read the state, queue occupancy and acquisition counters of the ADS1115 task. |
| [Capture Frame](jetson_orin/camera/capture.md) | Image contiguë, numéro de séquence et temps logique. |
| [Close Audio Codec](jetson_orin/audio/close.md) | Libérer le périphérique audio. |
| [Close Board Monitor](jetson_orin/monitor/close.md) | Libérer la référence même après une erreur. |
| [Close Camera](jetson_orin/camera/close.md) | Fermer le flux de la mire. |
| [Close CAN](jetson_orin/can/close.md) | Libérer le contrôleur. |
| [Close External Module](jetson_orin/analog/close.md) | Libérer le périphérique externe. |
| [Close GPIO](jetson_orin/gpio/close.md) | Remettre une sortie au repos avant de la libérer. |
| [Close GPIO](raspberry_pi/gpio/close.md) | Releases the line and invalidates its reference, even if an incoming error is set. |
| [Close I2C Bus](jetson_orin/i2c/close.md) | Libérer le bus. |
| [Close I2C Device](raspberry_pi/i2c/close.md) | Closes the device and invalidates every copy of its reference, even if an incoming error is set. |
| [Close Model](jetson_orin/inference/close.md) | Libérer la session de calcul. |
| [Close PWM Channel](jetson_orin/pwm/close.md) | Libérer le canal avec une consigne au repos. |
| [Close PWM Channel](raspberry_pi/pwm/close.md) | Disables and releases the PWM channel. The channel reference cannot be used again. |
| [Close SPI Bus](jetson_orin/spi/close.md) | Libérer le bus. |
| [Close SPI Device](raspberry_pi/spi/close.md) | Closes the device and invalidates every copy of its reference, even if an incoming error is set. |
| [Close Stream](jetson_orin/stream/close.md) | Libérer la file et sa tâche. |
| [Close UART](jetson_orin/uart/close.md) | Libérer le port et son tampon. |
| [Close UART](raspberry_pi/serial/close.md) | Closes the port and invalidates every copy of its reference, even if an incoming error is set. |
| [Configure ADC Stream](jetson_orin/adc/configure.md) | Configurer le flux du convertisseur externe |
| [Configure ADC Stream](raspberry_pi/adc/configure.md) | Configure an ADS1115 channel, converter rate, block period and bounded queue. Use Start Stream to begin acquisition. |
| [Configure GPIO](jetson_orin/setup/gpio.md) | Régler la voie GPIO |
| [Configure PWM Channel](jetson_orin/pwm/configure.md) | Configurer le canal PWM |
| [Configure PWM Channel](raspberry_pi/pwm/configure.md) | Sets and verifies period, pulse width in nanoseconds, and polarity while the channel is stopped. |
| [Configure SPI Device](jetson_orin/setup/spi.md) | Régler le périphérique SPI |
| [Configure SPI Device](raspberry_pi/spi/configure.md) | Applies and reads back the speed, mode, word size and bit order. |
| [Configure Stream](jetson_orin/setup/stream.md) | Configurer le flux |
| [Configure Stream](raspberry_pi/stream/configure.md) | Direction 1 acquires, 2 generates. Timing 1 is software; timing 2 requires qualified hardware. Policy 1 drops the oldest block, 2 stops acquisition when full, 3 holds the last generated value. |
| [Configure UART](jetson_orin/setup/uart.md) | Régler le port UART |
| [Configure UART](raspberry_pi/serial/configure.md) | Parity 0 none, 1 even, 2 odd. Flow control 0 none, 1 XON/XOFF, 2 RTS/CTS. |
| [Count CPU Cores](jetson_orin/performance/cores.md) | Nombre de cœurs présents et actifs. |
| [Create Stream](jetson_orin/stream/open.md) | File U32 de capacité explicite. À saturation, le producteur reçoit le nombre accepté. |
| [Download Vector](jetson_orin/compute/download.md) | Copier le résultat disponible vers le client. |
| [I2C Combined Transfer](jetson_orin/i2c/transfer.md) | Le premier octet sélectionne le registre. Écriture puis lecture avec le même pointeur. |
| [I2C Transfer](raspberry_pi/i2c/transfer.md) | Executes the ordered read and write messages as one I2C transaction. |
| [Identify Target](jetson_orin/target/identify.md) | Profil, mode d'accès, instance et horloge logique. |
| [Image to Tensor](jetson_orin/vision/to_tensor.md) | DBL normalisé de 0 à 1, forme [hauteur, largeur]. |
| [List Board Sensors](jetson_orin/monitor/capabilities.md) | Énumérer les sources disponibles sur ce profil. |
| [List Compute Backends](jetson_orin/vision/accelerators.md) | Annoncer les fournisseurs réellement exécutables dans ce profil. |
| [List Engines](jetson_orin/performance/engines.md) | Lister les moteurs de calcul ou de traitement disponibles. |
| [List Power Rails](jetson_orin/power/rails.md) | Lire les noms des voies mesurées sur le module. |
| [List Resources](jetson_orin/target/enumerate.md) | Alias, fournisseur, caractère simulé et propriétaire de chaque ressource. |
| [List Thermal Zones](jetson_orin/thermal/zones.md) | Lire les noms de zones disponibles. |
| [Modify PWM Pulse Width](jetson_orin/pwm/width.md) | Modifier la largeur d’impulsion PWM |
| [Modify PWM Pulse Width](raspberry_pi/pwm/modify.md) | Changes only the pulse width in nanoseconds while PWM is running. |
| [Open Audio Codec](jetson_orin/audio/open.md) | Codec externe virtuel mono PCM I16 à 48 kHz, en boucle. |
| [Open Board Monitor](jetson_orin/monitor/open.md) | Prendre un instantané au début du suivi. |
| [Open Camera](jetson_orin/camera/open.md) | Mire GRAY8 déterministe, 1 à 64 pixels par dimension. |
| [Open CAN](jetson_orin/can/open.md) | Boucle CAN classique, identifiant standard sur 11 bits. |
| [Open External Module](jetson_orin/analog/open.md) | Module ADC/DAC externe de démonstration, relié en boucle. |
| [Open GPIO](jetson_orin/gpio/open.md) | Réserver une ligne en entrée ou en sortie. La sortie virtuelle est reliée à l’entrée. |
| [Open GPIO](raspberry_pi/gpio/open.md) | Reserves a line by its target alias. The Boolean output input selects output mode. |
| [Open I2C Bus](jetson_orin/i2c/open.md) | Le périphérique témoin répond à l’adresse 7 bits 0x48. |
| [Open I2C Device](raspberry_pi/i2c/open.md) | Opens a device at the given address on an authorized target bus. |
| [Open Model](jetson_orin/inference/open.md) | Seul le modèle de référence moyenne-v1 est exécutable avec reference-cpu. |
| [Open PWM Channel](jetson_orin/pwm/open.md) | Réserver le générateur virtuel. |
| [Open PWM Channel](raspberry_pi/pwm/open.md) | Reserves the PWM channel identified by its alias on the target. Mode 1 selects hardware PWM. |
| [Open SPI Bus](jetson_orin/spi/open.md) | Témoin boucle MOSI/MISO, mode 0, de 1 à 1 000 000 Hz déclarés. |
| [Open SPI Device](raspberry_pi/spi/open.md) | Opens the SPI device identified by its alias on the target. |
| [Open UART](jetson_orin/uart/open.md) | Boucle locale 8N1 à 9600 ou 115200 bauds déclarés. |
| [Open UART](raspberry_pi/serial/open.md) | Parity 0 none, 1 even, 2 odd. Flow control 0 none, 1 XON/XOFF, 2 RTS/CTS. |
| [Read ADC Stream](jetson_orin/adc/read.md) | Lire le flux du convertisseur externe |
| [Read ADC Stream](raspberry_pi/adc/read.md) | Read one available block of signed ADC codes with one observation time in nanoseconds per sample. An empty queue returns empty arrays. |
| [Read Analog Sample](jetson_orin/analog/read.md) | Échantillonner le signal sur 12 bits et restituer la tension quantifiée. |
| [Read Board Alerts](jetson_orin/board/alerts.md) | Lire les alertes de la carte |
| [Read Board Alerts](raspberry_pi/board/alerts.md) | Read active power and thermal flags separately from events recorded since boot. |
| [Read Board Information](jetson_orin/board/information.md) | Lire les informations de la carte |
| [Read Board Information](raspberry_pi/board/info.md) | Read the board model and the revision code from the device tree. |
| [Read Capabilities](jetson_orin/target/capabilities.md) | Opérations offertes par un alias du profil actif. |
| [Read Clock Frequency](raspberry_pi/board/clock.md) | Read a supported clock in Hz, for example arm, core, v3d or isp. |
| [Read Cooling Fan Speed](raspberry_pi/board/fan.md) | Read the board PWM fan tachometer. An absent sensor returns an error. |
| [Read CPU Core](jetson_orin/performance/cpu.md) | Charge et fréquence d’un cœur numéroté à partir de zéro. |
| [Read Engine](jetson_orin/performance/engine.md) | Lire l’état du moteur demandé. |
| [Read Fan](jetson_orin/thermal/fan.md) | Vitesse, consigne PWM et défaut de rotation. |
| [Read GPIO](jetson_orin/gpio/read.md) | Lire le niveau logique de la ligne. |
| [Read GPIO](raspberry_pi/gpio/read.md) | Returns the current logical level of the reserved line. |
| [Read GPIO Edge](jetson_orin/gpio/edge.md) | Dépiler un front horodaté ou renvoyer présent = faux. |
| [Read GPIO Edge](raspberry_pi/gpio/poll_edge.md) | Reads one pending edge without waiting. The event reports whether an edge was available. |
| [Read GPU](jetson_orin/performance/gpu.md) | Activité GPU et fréquence de chaque groupe de calcul. |
| [Read Hardware Clock](jetson_orin/rtc/read.md) | Lire l’heure UTC de la carte |
| [Read Hardware Clock](raspberry_pi/board/rtc.md) | Read RTC0 in whole seconds since the Unix epoch. |
| [Read Memory Controller](jetson_orin/performance/emc.md) | Occupation et fréquence du contrôleur mémoire. |
| [Read Module Identity](jetson_orin/monitor/identity.md) | Lire le profil sans utiliser de numéro de série physique. |
| [Read Network Link](jetson_orin/system/network.md) | État de la liaison réseau simulée et débit négocié. |
| [Read PCM Block](jetson_orin/audio/read.md) | Lire dans l’ordre les échantillons disponibles. |
| [Read PMIC Temperature](jetson_orin/thermal/pmic.md) | Lire la température du PMIC |
| [Read PMIC Temperature](raspberry_pi/board/pmic.md) | Read the power controller temperature in degrees Celsius. |
| [Read Power Mode](jetson_orin/power/mode.md) | Budget du scénario virtuel, sans modification de la carte. |
| [Read Power Rail](jetson_orin/power/read.md) | Puissance instantanée du rail sélectionné. |
| [Read Power Rail](raspberry_pi/board/rail.md) | Read voltage, current and their product for a named PMIC rail such as VDD_CORE. USB and direct 5 V loads bypass the PMIC. |
| [Read Power Reset Event](jetson_orin/power/reset.md) | Lire la cause du redémarrage |
| [Read Power Reset Event](raspberry_pi/board/reset.md) | Read the raw PMIC reset reason recorded at boot. |
| [Read PWM Configuration](jetson_orin/pwm/status.md) | Lire la configuration PWM |
| [Read PWM Configuration](raspberry_pi/pwm/read_configuration.md) | Reads back period, pulse width, polarity and whether the channel is configured and enabled. |
| [Read PWM Settings](jetson_orin/pwm/read.md) | Relire la configuration appliquée au modèle. |
| [Read Rail Energy](jetson_orin/power/energy.md) | Intégrale de la puissance du rail depuis le démarrage virtuel. |
| [Read RAM](jetson_orin/system/memory.md) | Mémoire de la machine virtuelle en Mio. |
| [Read RTC Battery Voltage](jetson_orin/rtc/battery.md) | Lire la tension de pile |
| [Read RTC Battery Voltage](raspberry_pi/board/battery.md) | Read the backup battery input voltage. The reading alone does not establish battery presence. |
| [Read SoC Temperature](raspberry_pi/board/soc.md) | Read the internal processor temperature in degrees Celsius. |
| [Read Stream](raspberry_pi/stream/read.md) | Reads the next U32 block without waiting. An empty array means no block is available. |
| [Read Stream Samples](jetson_orin/stream/read.md) | Lire les échantillons acquis sur la cible. |
| [Read Stream Status](jetson_orin/stream/status.md) | Capacité, occupation, nombre accepté et refusé, état de la tâche. |
| [Read Supply Current Limit](jetson_orin/power/current_limit.md) | Lire la limite de courant |
| [Read Supply Current Limit](raspberry_pi/board/power_limit.md) | Read the bootloader supply current limit in mA. This is a rating, not a current measurement. |
| [Read Supply Events](jetson_orin/power/events.md) | État et nombre de fronts d’alerte depuis le démarrage. |
| [Read Supply Voltage](raspberry_pi/board/supply.md) | Read the measured external 5 V input in volts. |
| [Read Swap](jetson_orin/system/swap.md) | Occupation de la mémoire d’échange en Mio. |
| [Read System Status](jetson_orin/board/system.md) | Lire l’état du système |
| [Read System Status](raspberry_pi/board/system.md) | Read Linux uptime, total RAM and available RAM on the target. |
| [Read System Storage](jetson_orin/system/storage.md) | État du volume système simulé. |
| [Read Temperature](jetson_orin/thermal/read.md) | Lire la température de la zone sélectionnée. |
| [Read Throttling Status](jetson_orin/thermal/limits.md) | Distinguer les réductions de fréquence thermiques et électriques. |
| [Read UART](raspberry_pi/serial/read.md) | The byte limit is from 1 to 65536. A free delimiter input reads by size. A 0 ms timeout attempts an immediate read. |
| [Read UART Bytes](jetson_orin/uart/read.md) | Lire les octets disponibles, dans l’ordre. |
| [Read UART Until Delimiter](jetson_orin/uart/read_until.md) | Conserver les fragments jusqu’au délimiteur, inclus dans la réponse. |
| [Read Uptime](jetson_orin/monitor/uptime.md) | Temps depuis le démarrage de la carte virtuelle. |
| [Read USB Power Status](jetson_orin/power/usb.md) | Lire l’état de l’alimentation USB |
| [Read USB Power Status](raspberry_pi/board/usb_power.md) | Read the USB current limit setting and the overcurrent flag recorded during boot. |
| [Read Virtual Clock](jetson_orin/target/clock.md) | Temps logique en millisecondes depuis le début de la session. |
| [Receive CAN Frame](jetson_orin/can/receive.md) | Lire la plus ancienne trame ou signaler une file vide. |
| [Refresh Board Sample](jetson_orin/monitor/refresh.md) | Relire tous les capteurs au même instant. |
| [Release Buffer](jetson_orin/compute/close.md) | Annuler le travail virtuel restant et libérer la référence. |
| [Release Stream](raspberry_pi/stream/release.md) | Releases the task and invalidates its reference, even if an incoming error is set. |
| [Reserve Buffer](jetson_orin/compute/open.md) | Buffer DBL du fournisseur reference-cpu. CUDA exige un fournisseur qualifié. |
| [Run Inference](jetson_orin/inference/run.md) | Calculer sur CPU la moyenne du tenseur de référence. |
| [Send CAN Frame](jetson_orin/can/send.md) | Accepter jusqu’à 8 octets par trame. |
| [Set PWM](jetson_orin/pwm/set.md) | Fréquence de 1 à 100 000 Hz dans le modèle, rapport cyclique entre 0 et 1. |
| [SPI Duplex Transfer](jetson_orin/spi/transfer.md) | Renvoyer un octet reçu pour chaque octet émis. |
| [SPI Transfer](raspberry_pi/spi/transfer.md) | Executes the ordered write, read and duplex segments as one SPI transaction. |
| [Start PWM](jetson_orin/pwm/start.md) | Démarrer le PWM |
| [Start PWM](raspberry_pi/pwm/start.md) | Enables the configured PWM channel and reads its state. |
| [Start Stream](jetson_orin/stream/start.md) | Autoriser les échanges de la tâche. |
| [Start Stream](raspberry_pi/stream/start.md) | Starts an already configured stream task on the target. |
| [Stop PWM](jetson_orin/pwm/stop.md) | Arrêter le PWM |
| [Stop PWM](raspberry_pi/pwm/stop.md) | Disables the PWM output and keeps the channel reserved for another start or configuration. |
| [Stop Stream](jetson_orin/stream/stop.md) | Stop suspend les échanges et conserve les compteurs. |
| [Stop Stream](raspberry_pi/stream/stop.md) | Stops a stream task and retains its reference for inspection or release. |
| [Stream Status](raspberry_pi/stream/status.md) | Returns the current state, buffer usage and counters for a stream task. |
| [Submit Scale](jetson_orin/compute/submit.md) | Programmer une opération. Le résultat devient lisible après sa terminaison. |
| [Threshold Image](jetson_orin/vision/threshold.md) | Binarisation CPU à 0 ou 255. |
| [UART Bytes Available](jetson_orin/uart/available.md) | Nombre d’octets en attente. |
| [UART Bytes Available](raspberry_pi/serial/available.md) | Counts the bytes ready to read. |
| [Upload Vector](jetson_orin/compute/upload.md) | Transférer un vecteur de la longueur réservée. |
| [Wait for Result](jetson_orin/compute/wait.md) | Terminer la commande du buffer sur l’horloge logique du banc. |
| [Write Analog Voltage](jetson_orin/analog/write.md) | Régler le modèle de 0 à 3,3 V. |
| [Write GPIO](jetson_orin/gpio/write.md) | Piloter la sortie et enregistrer tout changement de niveau sur l’entrée. |
| [Write GPIO](raspberry_pi/gpio/write.md) | Writes a logical level to a reserved output line. |
| [Write PCM Block](jetson_orin/audio/write.md) | Déposer un bloc PCM borné. |
| [Write Stream](raspberry_pi/stream/write.md) | Queues one U32 block for generation. The count reports acceptance, independent of consumption. |
| [Write Stream Samples](jetson_orin/stream/write.md) | Écrire dans le flux de consignes PC vers carte. |
| [Write UART](raspberry_pi/serial/write.md) | Writes a U8 array and reports the number of bytes accepted, including on partial writes. |
| [Write UART Bytes](jetson_orin/uart/write.md) | Écriture partielle si le tampon de 4096 octets est plein. |

## Palette folders

| Entry | Purpose |
| --- | --- |
| [Audio and I2S](jetson_orin/audio.md) | Browse the Audio and I2S palette. |
| [Board Monitor](jetson_orin/monitor.md) | Browse the Board Monitor palette. |
| [Camera](jetson_orin/camera.md) | Browse the Camera palette. |
| [CAN](jetson_orin/can.md) | Browse the CAN palette. |
| [Compute and Buffers](jetson_orin/compute.md) | Browse the Compute and Buffers palette. |
| [External Acquisition](jetson_orin/analog.md) | Browse the External Acquisition palette. |
| [GPIO](jetson_orin/gpio.md) | Browse the GPIO palette. |
| [I2C](jetson_orin/i2c.md) | Browse the I2C palette. |
| [Images and Tensors](jetson_orin/vision.md) | Browse the Images and Tensors palette. |
| [Inference](jetson_orin/inference.md) | Browse the Inference palette. |
| [Jetson Orin](jetson_orin.md) | Browse the Jetson Orin palette. |
| [Performance](jetson_orin/performance.md) | Browse the Performance palette. |
| [Power Supply](jetson_orin/power.md) | Browse the Power Supply palette. |
| [PWM](jetson_orin/pwm.md) | Browse the PWM palette. |
| [Raspberry Pi](raspberry_pi.md) | Browse the Raspberry Pi palette. |
| [SPI](jetson_orin/spi.md) | Browse the SPI palette. |
| [System Resources](jetson_orin/system.md) | Browse the System Resources palette. |
| [Target and Diagnostics](jetson_orin/target.md) | Browse the Target and Diagnostics palette. |
| [Tasks and Streaming](jetson_orin/stream.md) | Browse the Tasks and Streaming palette. |
| [Thermal and Fan](jetson_orin/thermal.md) | Browse the Thermal and Fan palette. |
| [UART](jetson_orin/uart.md) | Browse the UART palette. |
