# HonoVK

**Driver Vulkan Customizado para Android baseado no Mesa PanVK.**

O **HonoVK** é um projeto experimental de driver Vulkan customizado baseado no **Mesa PanVK (27.0.0-devel)**, focado em GPUs **Arm Mali** e dispositivos Android rodando sobre o driver de kernel padrão (`mali_kbase`).

---

## Visão Geral

O HonoVK tem como objetivo explorar, melhorar e expandir o suporte Vulkan para GPUs Mali no Android por meio de desenvolvimento e testes contínuos de driver customizado.

---

## Principais Recursos (v2.0.0)

* **Compressão AFBC Interna Maximizada:** Libera compressão sem perdas AFBC para *render targets* com `STORAGE_BIT`, buffers de profundidade `D24S8` separados e superfícies `TRANSFER_DST`, reduzindo o gargalo da memória LPDDR4X.
* **Compatibilidade Total com DXVK 2.x e Texturas BC1–BC7:** Suporte nativo a `textureCompressionBC = true` ativado junto com filtragem anisotrópica equilibrada (`4x`) para jogos DirectX 9 e DirectX 11.
* **Pronto para Emulação de Nintendo Switch:** Decodificação rápida de hardware `decodeModeSharedExponent` (`VK_EXT_astc_decode_mode`) habilitada para texturas ASTC sem recompilação extra de shaders.
* **Ajuste de ALU Valhall e TMU:** Execução nativa em 16-bit (`shaderInt16`, `storageBuffer16BitAccess`), bloqueio de emulação lenta `FP64`, eliminação de escritas mortas (`nir_opt_dead_write_vars`) e `lod_bias` calibrado (`+0.45f`).
* **Auto-Boost Zero-Config:** Construtor nativo que ativa automaticamente `PAN_MESA_DEBUG=gofaster` e cache persistente de shaders de `512 MB` ao carregar o driver.
* **Compilação Nativa ARM64:** Compilado em modo `release` com `-O3 -march=armv8.2-a+dotprod+fp16 -mcpu=cortex-a76 -mtune=cortex-a76` e linkagem direta de símbolos (`-Wl,-Bsymbolic-functions -Wl,-O2`).

---

## Compatibilidade

* **GPUs alvo:** ARM Mali Valhall (G57, G68, G77, G78, G610, G710) e Bifrost (G52, G71, G76)
* **Dispositivo testado:** Samsung Galaxy A17 5G (MediaTek Helio G99 / Mali-G57 MC2)
* **Android:** Android 12+ (`minApi: 31`, testado no Android 16)
* **API do Driver:** Vulkan 1.3 / 1.4 (`Mesa 27.0.0-devel`)
* **Status:** Experimental

*A compatibilidade com outras GPUs Mali e dispositivos Android ainda está em validação.*

---

## Jogos Testados (Winlator)

* **Cuphead:** Desempenho fluido atingindo ~90 FPS estáveis sem artefatos visuais.
* **Katana ZERO:** Jogabilidade fluida atingindo 60 FPS estáveis sem flashes de tela branca.
* **Dead Space:** Estabilidade de quadros aprimorada com suporte completo ao DXVK 2.x.

---

## Downloads

Baixe a versão compilada mais recente na página de [Releases](https://github.com).

---

## Instalação

1. Baixe o pacote mais recente do HonoVK (`HonoVK-2.0.0.zip`).
2. Importe o arquivo ZIP diretamente em um gerenciador de drivers Vulkan compatível no Android (como o Winlator ou emuladores de Switch).
3. Selecione **HonoVK 2.0.0**.
4. Inicie seus jogos e aplicativos Vulkan.

*Os requisitos de instalação e a compatibilidade podem variar dependendo do aplicativo e do dispositivo.*

---

## Ajustes Opcionais

* **Desativar AFBC por jogo (Opcional):** Caso seja necessário para solucionar problemas gráficos em algum jogo específico, defina a seguinte variável de ambiente no seu launcher ou container:
  * **Nome:** `PANVK_DEBUG`
  * **Valor:** `noafbc`

---

## Status do Projeto

O **HonoVK** é um projeto experimental em desenvolvimento ativo. Recursos, compatibilidade e desempenho podem mudar entre as versões.

---

## Créditos

* [Mesa 3D Graphics Library](https://mesa3d.org)
* [PanVK](https://mesa3d.org)
* JimVulkan e contribuidores

---

## Licença

Este projeto inclui componentes sob múltiplas licenças de código aberto. Consulte os arquivos `LICENSE` e `NOTICE` incluídos no pacote para mais detalhes.
