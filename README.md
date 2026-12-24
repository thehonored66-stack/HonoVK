# HonoVK

**Driver Vulkan Customizado para Android baseado no Mesa PanVK.**

O **HonoVK** é um projeto experimental de driver Vulkan customizado baseado no **Mesa PanVK (27.0.0-devel)**, focado em GPUs **Arm Mali** e dispositivos Android rodando sobre o driver de kernel padrão (`mali_kbase`).

---

## Visão Geral

O HonoVK tem como objetivo explorar, melhorar e expandir o suporte Vulkan para GPUs Mali no Android por meio de desenvolvimento e testes contínuos de driver customizado, priorizando estabilidade de quadros, carregamento rápido de texturas e menor sobrecarga de CPU.

---

## Novidades da Versão v2.1.0

* **Zero-Overhead Memory Sync & Fast-Path de Descritores:** Elimina chamadas de sistema (`ioctl`) redundantes no mapeamento de memória (`vkMapMemory`) e ignora reenvios repetitivos de *descriptor sets*, reduzindo o gargalo de CPU em emuladores e *ports* nativos.
* **Priorização de Registradores FAU (UBO 0 e UBO 1):** Constantes principais de matrizes, câmera e materiais agora têm prioridade nos registradores ultrarrápidos FAU da arquitetura Mali Valhall.
* **Otimização Extra de Shaders Valhall (NIR):** Passes adicionais de simplificação algébrica (`nir_opt_algebraic`) e *peephole select* antes da compilação final, além de busca rápida de UBOs em 32 bits (substituindo `memcmp`) para compilar shaders mais rápido e reduzir engasgos.
* **Swapchain Linear MediaTek + AFBC Interno Completo:** Garante compatibilidade limpa com o compositor do Android (sem piscadas ou tela preta em chips MediaTek) enquanto preserva **100% da compressão AFBC** nos buffers internos e de profundidade para máxima largura de banda LPDDR4X.
* **Carregamento Imediato de Texturas BC1–BC7:** Transcodificação nativa via *compute shaders* diretamente na GPU Mali-G57, garantindo carregamento instantâneo e sem falhas em jogos DirectX (DXVK 2.x) e *ports* mobile.
* **Compilação Release Otimizada para Cortex-A76 / ARMv8.2-A:** Compilado em modo `release` puro (`b_ndebug=true`) com `-O3 -march=armv8.2-a+dotprod+fp16+crypto -mtune=cortex-a76 -fno-plt` e linkagem direta otimizada.

---

## Principais Recursos (Base v2.0.0)

* **Compatibilidade Total com DXVK 2.x e Texturas BC1–BC7:** Suporte nativo a `textureCompressionBC = true` ativado para jogos DirectX 9, 10 e 11.
* **Pronto para Emulação de Nintendo Switch:** Decodificação rápida de hardware `decodeModeSharedExponent` (`VK_EXT_astc_decode_mode`) habilitada para texturas ASTC sem recompilação extra de shaders.
* **Ajuste de ALU Valhall:** Execução nativa em 16-bit (`shaderInt16`, `storageBuffer16BitAccess`) e bloqueio de emulação lenta `FP64`.
* **Auto-Boost Zero-Config:** Construtor nativo que ativa automaticamente `PAN_MESA_DEBUG=gofaster` e cache persistente de shaders de `512 MB` ao carregar o driver.

---

## Compatibilidade

* **GPUs alvo:** ARM Mali Valhall (G57, G68, G77, G78, G610, G710) e Bifrost (G52, G71, G76)
* **Dispositivo testado:** Samsung Galaxy A17 5G (MediaTek Helio G99 / Mali-G57 MC2)
* **Android:** Android 12+ (`minApi: 31`, testado no Android 16)
* **API do Driver:** Vulkan 1.3 / 1.4 (`Mesa 27.0.0-devel`)
* **Status:** Experimental

*A compatibilidade com outras GPUs Mali e dispositivos Android ainda está em validação.*

---

## Jogos Testados

* **Cuphead (Winlator):** Desempenho fluido atingindo ~90 FPS estáveis sem artefatos visuais.
* **Katana ZERO (Winlator):** Jogabilidade fluida atingindo 60 FPS estáveis sem flashes de tela branca.
* **Dead Space (Winlator):** Estabilidade de quadros aprimorada com suporte completo ao DXVK 2.x.
* **Dark Souls Remastered (Port Nativo):** Carregamento imediato de texturas e estabilidade de quadros aprimorada.

---

## Downloads

Baixe a versão compilada mais recente na página de [Releases](https://github.com).

---

## Instalação

1. Baixe o pacote mais recente do HonoVK (`HonoVK-2.1.0.zip`).
2. Importe o arquivo ZIP diretamente em um gerenciador de drivers Vulkan compatível no Android (como o Winlator, Bannerlator ou emuladores de Switch).
3. Selecione **HonoVK 2.1.0**.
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
