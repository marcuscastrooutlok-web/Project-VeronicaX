# CONTINUIDADE — Project-VeronicaX Android ARM64

Última atualização: 2026-11-22

## Localização canônica deste trabalho

- Repositório: `marcuscastrooutlok-web/Project-VeronicaX`
- Branch de trabalho: `android-arm64`
- Arquivo: `CONTINUATION.md` (raiz)
- Conta GitHub: `marcuscastrooutlok-web`
- Não trabalhar em `master`; preservar a branch principal.
- Esta continuidade é específica do repositório Project-VeronicaX. Não confundir com o projeto anterior `recomp-codeveronica` / branch `android-rebuild`.

## Objetivo

Recompilar estaticamente Resident Evil Code: Veronica X (Xbox 360) para Android ARM64, gerando um APK nativo com ReXGlue/ReXRuntime. Não é para executar o jogo por emulação. A primeira meta é completar codegen do título no host Linux; depois compilar as fontes geradas com Android NDK, integrar runtime/backend Android e produzir/testar o APK.

Não declarar APK funcional até existir artefato APK verificável e teste real no aparelho.

## Entrada privada do jogo e proteção

- O XEX está no repositório privado `marcuscastrooutlok-web/recvx-private-build`, branch `veronicax-game-input`, em `game/Default.xex`.
- O workflow do repositório público faz checkout somente desse arquivo, valida a entrada e remove a cópia temporária ao final.
- Secret configurado no repo público: `VERONICAX_GAME_REPO_TOKEN`, com acesso de leitura ao conteúdo do repositório privado.
- Nunca solicitar, imprimir ou registrar o token.
- Nunca adicionar XEX, arquivos do jogo, chaves ou conteúdo protegido ao repositório público, APK ou artefatos públicos.
- Dados técnicos previamente verificados: XEX2; módulo interno `Bio_cv.exe`; Title ID `43430822`; Media ID `58A6EFFB`; Version 7; tamanho 13.774.848 bytes.
- A cópia privada foi comparada com o arquivo local anteriormente e conferiu. O hash usado no workflow é validação interna da cópia; não publicar nem solicitar reenvio do arquivo.

## Base técnica do SDK e Android

- ReXGlue SDK fixado no commit `bd833a2` (`0.10.0.24-dev.gbd833a2`).
- Patch específico de compatibilidade/correções do título: `patches/rexglue-sdk-bd833a2-veronicax.patch`.
  - Corrige invalidação de cópia GPU após alocação/commit em xmemory.
  - Protege `XThread::Resume` contra decremento abaixo de zero.
- Patch Android: `patches/rexglue-sdk-bd833a2-android.patch`.
  - Abrange Android/Bionic, JNI, SDL3 Android, Vulkan/Xenos, CMake, fences, logcat e xmemory.
- Script de compatibilidade: `scripts/probe-android-patch-compat.sh`.
- Workflow: `.github/workflows/android-sdk-patch-check.yml`.
- Patch compatível passou no workflow run [45036122669](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45036122669).
- Build do SDK Android ARM64 passou no run [45036455268](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45036455268).
- Commit de referência: `e079ef230a17484727bf4f5048e9c7d80a84ff9d`.
- Documentação Android: `docs/ANDROID_PORTING.md`, commit `db45e22aa85693b758e2f09654bf94e088442672`.

### Scaffold Android existente

- `android/app/src/main/cpp/CMakeLists.txt`
- `android/app/src/main/cpp/android_main.cpp`
- `android/app/src/main/AndroidManifest.xml`
- Java: `MainActivity.java`, `SetupActivity.java`
- Gradle: `android/app/build.gradle.kts`, `android/settings.gradle.kts`, `android/build.gradle.kts`, `android/gradle.properties`
- Scripts: `scripts/setup-android.sh`, `scripts/build-android.sh`
- Package ID: `org.veronicax.android`
- compileSdk 35; minSdk 28; targetSdk 32.
- NDK `27.2.12479018`; ABI `arm64-v8a`; AGP 8.7.3; CMake 3.31.1; C++23.
- SetupActivity permite selecionar a pasta do jogo no armazenamento primário. Não suporta SD/OTG neste momento. Deve preservar os arquivos originais.
- O scaffold não significa que o jogo já esteja integrado nem que exista APK funcional.

## Manifesto e scripts de codegen

- Manifesto: `veronicax_manifest.toml`.
- Comando do SDK: `rexglue codegen veronicax_manifest.toml`.
- Saídas esperadas: `generated/default/sources.cmake`, `generated/default/codegen.build.stamp`, `generated/default/veronicax_pch.h` e fontes C++ geradas.
- `scripts/codegen.sh`: executa o CLI com o manifesto e registra stdout em `notes/logs/codegen.stdout`; também mostra destinos não resolvidos.
- `scripts/refine_gaps.py`: analisa referências em `game/image.bin` (dados/vtables e pares lis+addi), compara cobertura das funções geradas e propõe funções pointer-only. Depende de `game/image.bin`.
- `scripts/scan_gaps.sh`: executa codegen e refiner em até 10 passes; atualmente não pode concluir a varredura sem `game/image.bin`.
- `scripts/find_gaps.py`: reconstrói a cobertura de funções geradas.
- `scripts/dump_image.sh`: depende de runtime host funcional em `out/build/dev-relwithdebinfo/veronicax` e gdb; despeja memória guest 0x82000000–0x82EE0000 em `game/image.bin`. Ainda não disponível porque codegen/build do jogo não foi concluído.
- Não tentar executar refiner ou dump sem os pré-requisitos.

## Histórico do codegen host

Workflow: `.github/workflows/android-codegen-check.yml`.

Falhas anteriores de toolchain:
- Run #5 [45058219224](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45058219224): `std::from_chars` float/double ausente em libc++18.
- Run #6 [45060601712](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45060601712): GCC13/libstdc++13 falhou com `std::expected`/`std::unexpected`.
- Run #7 [45064994212](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45064994212): GCC14/libstdc++14 apresentou a mesma incompatibilidade.
- Commit `ec52f5afbdbaf34cbf60c549ae690e62d0245696`: workaround de feature gate para `std::expected`, testado com Clang18 + libstdc++14, `-D__cpp_concepts=202002L`.
- Run #9 [45065900174](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45065900174), job `137341839903`: SDK compilou, XEX foi carregado e codegen executou; validação falhou com 218 branches/chamadas não resolvidas em 9 destinos.
- Destinos #9:
  - `0x827E9A60`: 206
  - `0x829E2470`: 4
  - `0x823D1438`: 2
  - `0x829E2458`: 1
  - `0x82221830`: 1
  - `0x82B85AE8`: 1
  - `0x828A7E40`: 1
  - `0x829E2244`: 1
  - `0x8281D028`: 1

## Diagnóstico de branches e limites de função

A investigação correta usa as instruções PowerPC da imagem já carregada/descriptografada pelo XEX, não bytes crus do arquivo. O fluxo interno inspecionado no SDK:
1. `ProjectRecompiler::Run` configura Runtime e carrega o XEX.
2. `LoadXexImage` processa/descriptografa seções executáveis.
3. `BinaryView::fromModule` cria a visão binária.
4. `CodegenContext::Create` e `Analyze` executam as fases de análise.
5. `phase_validate.cpp` reporta branch target que não pertence a nenhuma função.
6. `ctx.binary().translate(address)` fornece os bytes carregados para diagnóstico.

### Correções confirmadas após o run #10

- Run #10 [45069176393](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45069176393), job `137352054318`, commit `51c8ec74ccc7944b8e590a85a61b885120d919ed`.
- Diagnóstico confirmou:
  - `0x827E9A60`: `li r3,0; blr` (`38600000 4E800020`), função ReturnZero de 8 bytes, alvo de 206 branches.
  - `0x8281D028`: `stw r4,132(r3); blr`, setter de 8 bytes.
- Overrides adicionados a `config/functions.toml`, commit `cb921ed9c266eaf4ea4f348d887f5fada8d70c12`:
  ```toml
  [functions."0x827E9A60"]
  end = 0x827E9A68

  [functions."0x8281D028"]
  end = 0x8281D030
  ```
- Documentação desses limites em `notes/functions.md`, commit `c1e147eca86741a012fc2ed28e62cd192d2a9cf1`.
- O workflow passou a ser acionado também por alterações em `config/functions.toml` e `config/gaps.toml`, commit `fc1efd239b7d61bf0e595aa4a7abe63a77c01344`.

### Resultado do run #11

- Run #11 [45070793341](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45070793341), job `137357044699`: falhou na validação.
- Os dois destinos acima ficaram resolvidos.
- Restaram 11 chamadas não resolvidas em 7 destinos:
  - `0x829E2470`: 4
  - `0x823D1438`: 2
  - `0x829E2458`: 1
  - `0x82221830`: 1
  - `0x82B85AE8`: 1
  - `0x828A7E40`: 1
  - `0x829E2244`: 1

### Run #12 — diagnóstico ampliado

- Diagnóstico ampliado para 256 bytes antes e depois de cada alvo.
- Commit do workflow: `58d03b5a46ed67646ee02732fba3b4516965135c`.
- Run #12 [45073234687](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45073234687), job `137364675907`: terminou com falha.
- Erros exatos:
  ```
  UnresolvedCall (11):
    0x829E2470 from 0x829E21D4: b 0x829E2470 - target not in any function
    0x82221830 from 0x82221824: b 0x82221830 - target not in any function
    0x82B85AE8 from 0x82B85AA4: b 0x82B85AE8 - target not in any function
    0x829E2470 from 0x829E1D68: b 0x829E2470 - target not in any function
    0x828A7E40 from 0x828A7D18: b 0x828A7E40 - target not in any function
    0x829E2458 from 0x829E21EC: b 0x829E2458 - target not in any function
    0x823D1438 from 0x82541CB0: b 0x823D1438 - target not in any function
    0x823D1438 from 0x82541CC0: b 0x823D1438 - target not in any function
    0x829E2244 from 0x829E217C: b 0x829E2244 - target not in any function
    0x829E2470 from 0x829E21BC: b 0x829E2470 - target not in any function
    0x829E2470 from 0x829E2228: b 0x829E2470 - target not in any function
  ```

### Instruções observadas no run #12

Todos os valores abaixo vieram do dump de instruções carregadas/descriptografadas, não de análise de bytes crus.

- `0x829E2458`: começa com `7C7F1B78` (`mr r31,r3)); em 0x245C `48000008`; 0x2460 `7F9FE378`; 0x2464 `7FE4FB78`; 0x2468 `7FA3EB78`; 0x246C `4BFF6E15`; 0x2470 `817D0038` (`lwz r11,56(r29)`); 0x2474 `2F0B0000`; 0x2478 `409A0060`. Quatro branches apontam para 0x2470.
- `0x82221830`: `C0210070` (`lfs f1,112(r1)`); 0x21834 `489B3465`; 0x21838 `FDA00818`; 0x2183C `3D608200`; 0x21840 `39400002`; 0x21844 `9BBF000F`; 0x21848 `995F000E`; 0x2184C `C00B6884`; 0x21850 `ED8D0032`. O branch em 0x21824 salta 12 bytes até 0x21830, podendo indicar entrada alternativa.
- `0x82B85AE8`: `93BE0000`; 0x5AEC `7FE3FB78`; 0x5AF0 `38210080`; 0x5AF4 `4804E068`; 0x5AF8 `7D8802A6`; 0x5AFC `9181FFF8`; 0x5B00 `FBC1FFE8`; 0x5B04 `FBE1FFF0`; 0x5B08 `9421FF90`. Branch de origem 0x82B85AA4.
- `0x828A7E40`: `815F00E8`; 0x7E44 `393D0001`; 0x7E48 `552B043E`; 0x7E4C `7D7D5B78`; 0x7E50 `A10A0000`; 0x7E54 `7F0B4040`; 0x7E58 `4198FE58`; 0x7E5C `4800001C`. Branch de origem 0x828A7D18.
- `0x823D1438`: `816300F8`; 0x143C `7F0B2040`; 0x1440 `4D9A0020`; 0x1444 `3D630043`; 0x1448 `908300F8`; 0x144C `396B3E7C`; 0x1450 `814B0000`; 0x1454 `61490040`; 0x1458 `912B0000`. Dois branches de origem 0x82541CB0 e 0x82541CC0. O trecho 0x1418–0x1434 contém loop backward; não classificar como função independente sem análise adicional.
- `0x829E2244`: 0x2240 `38CBDCE0`; 0x2244 `389D0010`; 0x2248 `807D0000`; 0x224C `4BFCF54D`; 0x2250 `937D0034`; 0x2254 `4800021C`; 0x2258 `38600050`; 0x225C `4BFF16BD`; 0x2260 `28030000`; 0x2264 `418201FC`. Não há prologue óbvio em 0x2244; branch de origem 0x829E217C.
- `0x829E2470`: instrução inicial `lwz r11,56(r29)`, seguida de teste/branch; não há prologue claro.
- `0x829E2458` e `0x829E2470` são próximos; ainda é necessário determinar se são duas entradas legítimas ou blocos da mesma função.

## Estado atual dos arquivos de configuração

### `config/functions.toml`

Contém os overrides manuais:
- `0x823D01B8` até `0x823D01E0`.
- `0x827E8580` até `0x827E8588`, nome `ReturnZero`.
- `0x8281BAF8` até `0x8281BB00`.
- `0x827F3088` até `0x827F30C8` (wrapper de abertura de arquivo, observado em crash de runtime).
- `0x827E9A60` até `0x827E9A68` (ReturnZero confirmado no dump carregado).
- `0x8281D028` até `0x8281D030` (setter de 8 bytes confirmado no dump carregado).

**Não adicionar limites para os sete destinos restantes sem evidência forte.** O objetivo é evitar fragmentar funções reais e causar retornos antecipados/corrupção de estado.

### `config/gaps.toml`

- Arquivo gerado pelo processo de refinamento; contém funções pointer-only/vtable.
- Na região 0x829E21xx há entradas curtas consecutivas:
  - 0x829E2178–0x829E2198
  - 0x829E2198–0x829E219C
  - 0x829E21B0–0x829E21C0
  - 0x829E21C0–0x829E21D0
  - 0x829E21D0–0x829E21E0
  - 0x829E21E0–0x829E21F0
  - 0x829E21F0–0x829E2200
  - 0x829E2200–0x829E2210
  - 0x829E2210–0x829E2220
  - 0x829E2220–0x829E2230
  - 0x829E2230–0x829E2240
- O destino 0x829E2244 está 4 bytes após a última entrada; investigar a relação antes de criar uma fronteira.
- Na região 0x828A7Dxx existem entradas 0x828A7D18–0x828A7D20, 0x828A7D38–0x828A7D40 e 0x828A7D58–0x828A7D60; 0x828A7E40 ainda precisa ser classificado.
- Na região 0x82B85Axx existem entradas 0x82B85A88–0x82B85A90, 0x82B85A98–0x82B85AA0, 0x82B85AA0–0x82B85AA8, 0x82B85AA8–0x82B85AB0 e 0x82B85AB0–0x82B85AB8; o destino 0x82B85AE8 ainda precisa ser classificado.
- O destino 0x82221830 fica depois das entradas 0x82221808–0x82221818 e 0x82221818–0x82221828; branch 0x82221824 salta para ele.
- O destino 0x823D1438 não está confirmado como função independente.

### `notes/functions.md` e `notes/gaps_rejected.txt`

- `notes/functions.md` registra evidências dos limites manuais e regras de identificação de pointer-only functions.
- `notes/gaps_rejected.txt` registra candidatos rejeitados: nunca referenciados, dentro de funções reais, alvos internos de branches, jump tables, padding/dados ou stubs. Não ignorar esses registros ao revisar candidatos.

## Próxima sequência obrigatória

1. Inspecionar as funções de origem dos 11 branches e as entradas vizinhas em `config/gaps.toml`, principalmente 0x829E21xx/0x829E22xx, 0x822218xx, 0x82B85Axx e 0x828A7Dxx.
2. Ler a implementação do analyzer/codegen para entender se os branches representam entradas alternativas, blocos internos, chamadas/tail branches ou limites que precisam de suporte de múltiplas entradas.
3. Determinar a relação entre 0x829E2458 e 0x829E2470; não criar dois limites automaticamente.
4. Determinar se 0x829E2244 está conectado a uma função adjacente ou a um bloco interno; a distância de 4 bytes após a entrada 0x829E2230–0x829E2240 não é prova suficiente.
5. Não editar `config/functions.toml` nem `config/gaps.toml` até existir evidência suficiente.
6. Corrigir o codegen validation até zerar os 11 unresolved calls; repetir workflow e documentar run/commit.
7. Depois de codegen validado, gerar fontes, auditar imports/stubs/switch tables e compilar o título para Android ARM64.
8. Só então gerar APK e validar no aparelho.

## Última posição confirmada (2026-11-22)

- Workflow codegen mais recente analisado: run #12, ID `45073234687`; job `137364675907`; falhou com 11 branches não resolvidos em 7 destinos.
- Não houve correção de configuração após a análise do run #12.
- `config/functions.toml` e `config/gaps.toml` permaneceram intactos.
- A inspeção documental mais recente identificou a sequência de entradas em torno de 0x829E21xx e reforçou que não se deve presumir uma nova fronteira em 0x829E2244.
- Não há APK final funcional confirmado. O trabalho está na fase de validação do codegen host, antes da geração completa do código e integração final Android.

## Regras de trabalho e comunicação

- Ao receber “Ok”, continuar a próxima etapa concreta sem perguntar novamente.
- Evitar investigações repetidas e não voltar a etapas já concluídas sem uma razão técnica.
- Não afirmar sucesso sem evidência de workflow/artefato/teste.
- Sempre informar repositório, branch e caminho do arquivo quando houver atualização.
- Preservar os commits e correções existentes; não recomeçar do zero.
- Registrar no arquivo de continuidade cada nova evidência, alteração, commit e workflow relevante.


## Inspeção do código interno do ReXGlue (SDK bd833a2) — 2026-11-22

Arquivos inspecionados diretamente no repositório upstream `rexglue/rexglue-sdk`, ref `bd833a2`:
- `src/codegen/phase_gapfill.cpp`
- `src/codegen/function_scanner.cpp`
- `src/codegen/phase_discover.cpp`
- `src/codegen/phase_register.cpp`
- `src/codegen/phase_scan.cpp`
- `src/codegen/function_graph.cpp`
- `src/codegen/phase_merge.cpp`
- `src/codegen/analyze.cpp`

### Regras confirmadas no código

1. Pipeline: Register → Scan → Discover → GapFill → Merge → Validate.
2. `FunctionGraph::addUnresolvedJumpToFunction` resolve imediatamente apenas quando o destino já é uma entrada registrada (`getFunction(target)`) ou import. Caso contrário, grava o salto como unresolved.
3. `FunctionGraph::tryResolveFunction` tenta, nesta ordem: (a) destino como label interno dentro dos blocos da própria função (`tryResolveAsInternalLabel`); (b) destino igual à base de outra função registrada; (c) destino como import. Não há regra geral que converta endereço próximo ou pertencente a outra função em chamada externa.
4. `FunctionNode::tryResolveAgainst` também exige igualdade exata entre destino e base da função recém-adicionada.
5. `phase_gapfill.cpp::splitRegionOnTerminators` separa regiões em `blr` e em branch `b` somente quando o destino já pertence a `knownCallables`. Depois, GapFill ignora segmentos cujo início já é entrada ou está dentro de uma função existente.
6. `discover_blocks` para ao encontrar outra entrada conhecida; branches incondicionais podem ser tratados como internos ou tail calls conforme entradas conhecidas, região, distância e padrão de prólogo.
7. `FunctionNode::containsAddress` verifica blocos descobertos; para CONFIG/PDATA também confia no tamanho declarado. Portanto, limites manuais excessivos podem classificar código alheio como interno e gerar regressões.

### Consequência para os 11 unresolved do run #12

A ausência de uma entrada exata registrada ou de um bloco interno cobrindo o destino é suficiente para manter o salto pendente. Isso confirma o mecanismo do erro, mas **não prova** que todos os sete endereços sejam funções independentes. Em particular:
- 0x829E2458 e 0x829E2470 podem ser duas entradas ou blocos de uma mesma função; não duplicar limites sem confirmar.
- 0x829E2244 fica logo após a faixa curta 0x829E2230–0x829E2240; proximidade não prova fronteira.
- 0x82221830 é alvo de branch a partir de 0x82221824 e pode ser entrada alternativa.
- 0x823D1438 tem loop anterior e precisa de análise de fluxo antes de ser separado.
- 0x82B85AE8 e 0x828A7E40 ainda precisam ser comparados com o fluxo completo das funções de origem e os blocos descobertos.

### Estado após esta inspeção

- Nenhuma alteração em `config/functions.toml` ou `config/gaps.toml`.
- Nenhum novo workflow foi disparado; nenhuma correção foi presumida.
- Próximo passo: obter no log/diagnóstico do codegen os limites efetivos dos blocos descobertos para cada função de origem e confrontar os sete destinos com esses blocos e com as entradas já registradas. Só então decidir se cada endereço exige override, expansão de bloco ou correção do manifesto/analyzer.


## Confirmação do log completo do run #12 — 2026-11-22

Foi baixado e conferido o log completo do job `codegen` (job `137364675907`) do run `45073234687`.
- Checkout do projeto e do XEX privado, validação/staging do XEX e build do codegen host: sucesso.
- Todas as fases do analyzer foram executadas: Register, Scan, Discover, GapFill, Merge e Validate.
- O processo falhou exclusivamente na validação final: `11 unresolved calls`, após 58,3 s; os passos de verificar fontes/CMake gerados foram pulados porque a validação falhou.
- O XEX privado foi removido do workspace no cleanup do job.
- A lista de 11 branches coincide com a já registrada acima; não surgiu um novo erro de build do SDK nem de leitura do XEX.

**Decisão para evitar retrabalho:** não repetir build do SDK nem coleta ampla de instruções. A próxima ação deve focar apenas nos quatro grupos de origem que aparecem no log: `0x829E21xx` (inclui quatro saltos para `0x829E2470`, um para `0x829E2458` e um para `0x829E2244`), `0x82221824`, `0x82B85AA4`, `0x828A7D18` e `0x82541CB0/0x82541CC0`. Determinar a cobertura de blocos dessas funções e fazer uma única correção mínima baseada nisso. Não reexecutar workflow até haver alteração concreta.


## Diagnóstico de propriedade do grafo — run #13 (2026-11-22)

- Instrumentação temporária adicionada ao workflow para imprimir função de origem, blocos conhecidos e proprietário do destino para os sete endereços pendentes.
- Commit: `9665d0ad7870ae8da31ca74db2ce7ce577a15fb3`.
- Run #13: [45086169944](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45086169944), job `137405199206`; SDK/codegen compilou e executou até Validate, que falhou novamente com 11 unresolved calls.
- Para todos os sete destinos, `target_owner=none` e `target_is_entry=false`: nenhum estava registrado como entrada nem coberto por função conhecida.
- Origens/blocos registrados:
  - `0x829E2470`: origens `0x829E21D0`, `0x829E1D60`, `0x829E1D38`, `0x829E21B0`, `0x829E2230`, `0x829E2220`; blocos CONFIG de 8–40 bytes.
  - `0x829E2458`: origem `0x829E21E0`, bloco CONFIG de 16 bytes.
  - `0x829E2244`: origem `0x829E2178`, bloco CONFIG de 8 bytes.
  - `0x82221830`: origem `0x82221818`, bloco CONFIG de 16 bytes.
  - `0x82B85AE8`: origens `0x82B85AB0`, `0x82B85AA0`, `0x82B85A98`; blocos CONFIG de 8 bytes.
  - `0x828A7E40`: origem `0x828A7D18`, bloco CONFIG de 4 bytes.
  - `0x823D1438`: origem `0x82541C88`, autoridade `gap_fill`, blocos de 0x2C e 0x10 bytes.
- O log imprime cada registro duas vezes durante a validação; a contagem final continua sendo 11 unresolved calls, não 22.
- Instruções carregadas confirmadas nos alvos: 0x829E2458=`7C7F1B78`, 0x829E2470=`817D0038`, 0x823D1438=`816300F8`, 0x82221830=`C0210070`, 0x82B85AE8=`93BE0000`, 0x828A7E40=`815F00E8`, 0x829E2244=`389D0010`.
- **Conclusão:** os destinos não pertencem a nenhum bloco/função conhecido após Merge. Isso ainda não prova que cada destino seja início de função independente. Não foram alterados `config/functions.toml` nem `config/gaps.toml`.
- Próxima ação delimitada: analisar limites e fluxo das regiões-alvo (especialmente 0x829E2458–0x2470, 0x829E2240–0x2264 e o loop anterior a 0x823D1438), e só então escolher a menor correção. A instrumentação é temporária no workflow; não altera permanentemente o SDK upstream.

Local desta continuidade: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo raiz `CONTINUATION.md`.


## Correção de um branch alvo confirmado — 2026-11-24

- Run #14: [45096009888](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45096009888), job `137435849213`, confirmou novamente os 11 unresolved e forneceu dump de instruções carregadas do XEX em torno dos sete destinos.
- O alvo `0x823D1438` foi analisado diretamente: sequência leaf de 10 instruções entre `0x823D1438` e `0x823D145C`, terminando em `blr` em `0x823D145C`; o próximo código em `0x823D1460` inicia outra rotina. Dois branches de `0x82541C88` entram exatamente em `0x823D1438`.
- Correção aplicada em `config/functions.toml`: `0x823D1438` com fim exclusivo `0x823D1460`. Documentação registrada em `notes/functions.md`.
- Commits: config `84f54c8b7f6b8b330fec0867b99614a28c6023f0`; notas `33a6fdec90ca4eacbce12d044f880140e334d037`.
- Os outros seis destinos não foram alterados: ainda exigem identificar os limites corretos, sem inventar entradas de função.
- A alteração dispara o workflow de codegen pela regra de paths. Verificar o próximo run antes de qualquer correção adicional.

Local desta continuidade: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo raiz `CONTINUATION.md`.


## Atualização técnica — runs #15/#16 e análise do GapFill/Scanner (2026-11-25)

### Resultado dos workflows após corrigir 0x823D1438

- Run #15: [45317094587](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45317094587), commit `84f54c8b7f6b8b330fec0867b99614a28c6023f0` (override de 0x823D1438).
- Run #16: [45317098431](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45317098431), job `138186446398`, commit `33a6fdec90ca4eacbce12d044f880140e334d037` (notas de funções).
- Run #16 herdou o override de 0x823D1438 e confirmou que os dois branches para esse endereço foram resolvidos.
- Resultado: unresolved caiu de 11 para **9**, em seis destinos:
  - `0x829E2470`: 4 branches
  - `0x82221830`: 1
  - `0x82B85AE8`: 1
  - `0x828A7E40`: 1
  - `0x829E2458`: 1
  - `0x829E2244`: 1
- Chamadores exatos reportados no log #16:
  ```
  0x829E2470 from 0x829E21D4
  0x82221830 from 0x82221824
  0x82B85AE8 from 0x82B85AA4
  0x829E2470 from 0x829E1D68
  0x828A7E40 from 0x828A7D18
  0x829E2458 from 0x829E21EC
  0x829E2244 from 0x829E217C
  0x829E2470 from 0x829E21BC
  0x829E2470 from 0x829E2228
  ```
- A instrumentação `VX_GRAPH` manteve `target_owner=none` e `target_is_entry=false` para os seis destinos. Os chamadores são blocos com autoridade CONFIG.
- Nenhum APK foi produzido; o bloqueio continua no codegen host / validação.

### Scanner: condição que produz os unresolved

Arquivo upstream inspecionado diretamente em `rexglue/rexglue-sdk`, ref fixada `bd833a2`: `src/codegen/function_scanner.cpp`, função `discoverBlocks()`.

- `funcEnd = pdataSize > 0 ? entryPoint + pdataSize : containingRegion.end`.
- Para funções CONFIG, `phase_discover.cpp` passa somente o tamanho explicitamente declarado; não herda tamanho PDATA quando CONFIG tem size zero.
- `isInternalTarget(t)` considera interno apenas quando `entryPoint <= t < funcEnd` e o destino ainda não é uma função conhecida.
- Em branch incondicional, destino classificado como interno vira label/bloco interno; caso contrário é registrado como tail call externo e unresolved branch.
- Assim, os branches remanescentes saem dos limites que o scanner está usando para cada chamador (ou são destinos conhecidos como função; os logs confirmam que não são entradas conhecidas). Isso explica por que os destinos são tratados como externos, mas não prova que sejam funções independentes.

### GapFill: código efetivo e risco de correção ingênua

Arquivo upstream: `src/codegen/phase_gapfill.cpp`, ref `bd833a2`.

- `splitRegionOnTerminators()` percorre a região de código e separa segmentos em `blr` e em branch incondicional `b` apenas quando o destino já está em `knownCallables` (exceto tail recursion para o início do segmento).
- Para cada segmento, `gapFillCodeRegions()`:
  1. ignora se o início já é entrada;
  2. ignora o segmento inteiro se `graph.getFunctionContaining(segment.start)` retorna função;
  3. ignora dados de exceção;
  4. caso contrário, registra o segmento inteiro como GAP_FILL.
- Depois chama `discoverPendingFunctions()` para descobrir blocos dos GAP_FILL e executa `cleanupAbsorbedGapFills()`.
- O defeito potencial está no filtro por início do segmento: não verifica se há subtrechos posteriores ainda não cobertos por blocos descobertos. Um segmento cujo início cai dentro de uma função existente pode ser descartado integralmente mesmo que contenha endereços posteriores não cobertos.
- **Cuidado essencial:** `FunctionNode::containsAddress()` em `src/codegen/function_graph.cpp` retorna true para o intervalo linear quando não há blocos. Quando existem blocos, verifica os blocos, mas para autoridades CONFIG e PDATA também confia no tamanho declarado mesmo que nenhum bloco cubra o endereço. Portanto, não usar simplesmente `getFunctionContaining()` como teste de cobertura real.
- O pipeline é Register → Scan → Discover → GapFill → Merge → Validate. GapFill roda depois da descoberta inicial; é necessário verificar os blocos reais das funções CONFIG/PDATA nessa etapa antes de definir a correção.
- Hipótese de causa: GapFill pode ignorar uma região inteira porque o início do segmento está dentro de uma função já registrada, deixando trechos posteriores descobertos. Essa hipótese é consistente com o código, mas ainda precisa ser demonstrada para os seis destinos específicos.
- Não aplicar subtração de intervalos baseada apenas em `getFunctionContaining()`: CONFIG/PDATA podem reivindicar intervalos presumidos, e isso poderia criar GAP_FILL dentro de dados/trechos que pertencem logicamente a uma função ou fragmentar uma função real.

### Config/gaps e contexto dos seis destinos

`config/gaps.toml` contém vários intervalos curtos gerados por heurísticas de pointer/vtable, incluindo:

- `0x829E2178–0x829E2198`, e entradas curtas sucessivas de `0x829E2198` até `0x829E2240` (subfaixas de 4–16 bytes).
- `0x829E2458–0x829E2478`.
- `0x82221808–0x82221818` e `0x82221818–0x82221828`.
- `0x828A7D18–0x828A7D20`, `0x828A7D38–0x828A7D40`, `0x828A7D58–0x828A7D60`, além de faixas posteriores a partir de `0x828A7EF8`.
- `0x82B85A88–0x82B85A90`, `0x82B85A98–0x82B85AA0`, `0x82B85AA0–0x82B85AA8`, `0x82B85AA8–0x82B85AB0`, `0x82B85AB0–0x82B85AB8`.

Observações de fluxo/instruções já verificadas:
- `0x829E2244`: instrução `addi r4,r29,16`; parece continuação de sequência e não tem prólogo claro. O endereço fica 4 bytes depois do intervalo `0x829E2230–0x829E2240`; isso não é prova de nova função.
- `0x829E2458`: começa com `mr r31,r3`, segue com branches/instruções de movimentação e chamada; `0x829E2470` começa com `lwz r11,56(r29)`. Os dois endereços parecem parte de uma sequência contínua/blocos da mesma região, não há evidência para declarar duas funções separadas.
- `0x82221830`: começa com `lfs f1,112(r1)`; branch de `0x82221824` salta para ele. Não há prólogo evidente.
- `0x828A7E40`: começa com `lwz r11,232(r31)`, dentro de loop/continuação de fluxo anterior, sem prólogo evidente.
- `0x82B85AE8`: começa com `stw r30,0(r29)`, seguido de movimentação de argumento, ajuste de stack e branch; sequência seguinte contém instruções que parecem prólogo em `0x82B85B08`. Precisa de CFG completo para determinar se é bloco interno ou entrada/tail entry.
- Não adicionar seis funções artificiais em `config/functions.toml`.

### Próxima ação técnica obrigatória

1. No SDK `bd833a2`, inspecionar a representação de `CodeRegion`, os blocos armazenados nos `FunctionNode` após Discover e como `discoverPendingFunctions()` altera os blocos antes/depois de GapFill.
2. Determinar quais endereços dos seis destinos são cobertos por blocos reais e quais apenas por ranges CONFIG/PDATA.
3. Verificar se GapFill está descartando segmento cujo início é coberto mas que contém subtrechos posteriores sem bloco. Se confirmado, implementar correção que calcule cobertura com blocos/instruções reais, preservando as faixas declaradas e sem criar GAP_FILL em dados ou dentro de funções válidas.
4. Analisar os fluxos de origem/destino dos seis unresolved; não converter automaticamente cada branch em função.
5. Criar patch local dedicado do SDK no repositório Project-VeronicaX (não alterar o upstream pinned), com teste/regressão se viável.
6. Rodar o workflow host codegen apenas depois de uma alteração concreta; confirmar a lista de unresolved. Só avançar para build Android depois de Validate passar.
7. Atualizar este arquivo novamente após evidência/alteração nova. Não atualizar apenas para registrar tentativas sem resultado.

### Estado de execução e artefatos

- Último run analisado: #16, ID `45317098431`, job `138186446398`; 9 unresolved em seis destinos.
- SDK pin continua `bd833a2`.
- Nenhuma correção GapFill foi implementada ainda.
- `config/functions.toml` mantém a correção comprovada de `0x823D1438` (fim exclusivo `0x823D1460`), que eliminou dois unresolved.
- `config/gaps.toml` não foi alterado nesta etapa.
- Não há APK funcional ou APK novo confirmado.
- Não solicitar XEX nem PAT; não expor o secret.

Local desta continuidade: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo raiz `CONTINUATION.md`.


## Confirmação direta do scanner e da cobertura de funções — 2026-11-25

Inspeção direta nos arquivos do SDK upstream rexglue/rexglue-sdk, ref bd833a2. Nenhuma alteração no SDK ou no código do projeto foi feita nesta inspeção.

### Três comportamentos confirmados no código

1. **GapFill descarta o segmento inteiro pelo endereço inicial.** Em src/codegen/phase_gapfill.cpp, gapFillCodeRegions() ignora o segmento inteiro se graph.getFunctionContaining(segment.start) retorna uma função. Não há divisão do segmento em subintervalos para preservar trechos posteriores ainda sem cobertura. A hipótese registrada acima está confirmada como comportamento real; ainda é necessário provar quais bytes dos seis destinos são recuperáveis por essa correção.

2. **O scanner não recebe limite do GAP_FILL.** Em src/codegen/phase_discover.cpp, discoverFunction() passa node->size() como tamanho apenas para CONFIG. Para outras autoridades, só usa ctx.scan.pdataSizes quando existe entrada PDATA. GAP_FILL não tem esse tamanho PDATA. Em src/codegen/function_scanner.cpp, discoverBlocks() calcula funcEnd = containingRegion.end quando pdataSize == 0. Assim, o tamanho do segmento GAP_FILL não limita a leitura.

3. **A expansão por jump table é outro caminho que ultrapassa o limite.** Em discoverBlocks(), quando encontra destino de jump table fora de funcEnd mas dentro da região executável, aumenta funcEnd para target + 4. Isso é útil para funções normais com switch cases fora de linha e deve continuar habilitado para CONFIG/PDATA; para GAP_FILL será necessário um modo estrito que não expanda o limite. Os destinos da tabela não podem ser apagados nem reclassificados arbitrariamente: a correção precisa preservar os destinos originais e deixar explícito como destinos fora do intervalo GAP_FILL são resolvidos.

### Semântica adicional confirmada

- FunctionNode::containsAddress() em src/codegen/function_graph.cpp primeiro aplica o intervalo [base_, base_ + size_); se não houver blocos, considera todo esse intervalo coberto; se houver blocos, testa os blocos e depois considera todo o intervalo coberto para autoridades CONFIG e PDATA.
- FunctionNode::discover() aumenta size_ até o fim do bloco mais distante. Portanto, para CONFIG/PDATA, o valor usado depois em containsAddress() pode ser maior que o tamanho originalmente declarado. Uma correção de cobertura não deve presumir que node->size() ainda representa exclusivamente o tamanho original do manifesto/PDATA.
- src/codegen/phase_scan.cpp cria code regions por sequências de palavras não nulas em seções executáveis; scan.dataRegions é uma informação separada. O cálculo de trechos livres deve continuar dentro de scan.codeRegions e não atravessar dados/padding.

### Requisitos da implementação — antes de alterar o SDK

1. Calcular intervalos protegidos por autoridade usando a fonte correta: blocos descobertos para cobertura real e os limites declarados originais de CONFIG/PDATA quando aplicável. Não usar apenas o bounding range mutável de node->size().
2. Subtrair os intervalos protegidos de cada segmento GAP_FILL e registrar somente subintervalos livres; não descartar o segmento inteiro por causa do primeiro endereço.
3. Passar ao scanner o tamanho explícito do subintervalo GAP_FILL e adicionar modo estrito para impedir expansão de funcEnd por destinos de jump table fora dele.
4. Manter a expansão atual de jump tables para CONFIG/PDATA e outras funções normais. Preservar todos os destinos manuais/automáticos; para destino fora do limite GAP_FILL, resolver como destino externo/entrada independente de maneira explícita, sem gerar label interno fora do bloco.
5. Criar teste de regressão para: segmento que começa dentro de função existente mas contém lacuna posterior; GAP_FILL que tenta ler além do próprio tamanho; jump table normal de CONFIG/PDATA com destino fora do PDATA; e destinos legítimos de tabela mantidos no grafo.
6. Só então aplicar patch local ao SDK fixado e executar o workflow de validação. Não alterar config/functions.toml nem config/gaps.toml para mascarar os unresolved.

### Estado desta inspeção

- Nenhum arquivo de código alterado; nenhum commit de código; nenhum workflow iniciado.
- A correção de 0x823D1438 continua sendo a única alteração funcional posterior ao run #12; o run #16 continua sendo a referência de 9 unresolved em seis destinos.
- Próximo trabalho: implementar/testar a correção de GapFill + limite estrito no patch local do SDK, preservando a semântica de jump tables para CONFIG/PDATA.

Local desta continuidade: marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo raiz CONTINUATION.md.


## Continuação — integração da correção ao workflow — 2026-11-25

A leitura dos workflows mostrou uma diferença importante que precisa ser corrigida antes da validação:

- .github/workflows/android-codegen-check.yml clona rexglue/rexglue-sdk em bd833a2 e insere diagnósticos temporários, mas não aplica o patch do projeto antes de compilar e executar o codegen.
- scripts/check-android-sdk-build.sh aplica o patch VeronicaX e depois o patch Android/Bionic. Portanto, o workflow de codegen e o workflow de build não estão validando exatamente a mesma árvore de SDK.
- patches/rexglue-sdk-bd833a2-veronicax.patch contém somente alterações de memória/thread (xmemory.h, xmemory.cpp e xthread.cpp); ainda não contém a correção de GAP_FILL/scanner.

### Consequência e plano imediato

A correção do codegen deve ser mantida em patch separado e versionado contra bd833a2, para não misturar o ajuste de análise com as mudanças de runtime Android. O workflow de codegen deverá aplicar, nesta ordem, o patch VeronicaX existente e o novo patch de codegen antes de inserir diagnósticos/compilar. O workflow de build Android deverá aplicar o mesmo patch de codegen entre o patch VeronicaX e o patch Android/Bionic.

A inspeção também confirmou que FunctionNode expõe base(), size(), blocks() e containsAddress(), mas não preserva um campo público para o tamanho originalmente declarado depois de discover() ampliar size_. O cálculo de intervalos protegidos deverá usar os blocos descobertos e ctx.scan.pdataSizes; para CONFIG com tamanho declarado será necessário preservar explicitamente esse tamanho original, em vez de confiar no size() mutável.

Estado: nenhum código ou patch funcional alterado; nenhum workflow iniciado. Próxima implementação: preservar o tamanho declarado original, subtrair intervalos protegidos dos segmentos GAP_FILL, limitar estritamente a descoberta GAP_FILL e manter destinos de jump table fora do intervalo como referências externas resolvíveis, sem alterar a semântica normal CONFIG/PDATA.

Local: marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md.


## Correção GAP_FILL — implementação inicial — 2026-11-25

Foi criado o patch `patches/rexglue-sdk-bd833a2-codegen-gapfill.patch` para a fase `src/codegen/phase_gapfill.cpp` do ReXGlue fixado em `bd833a2`.

Alterações implementadas no patch:
- Subtrai dos segmentos candidatos os blocos já descobertos por funções não-GAP_FILL.
- Preserva os intervalos explicitamente declarados em CONFIG usando `ctx.Config().functions` (não usa `FunctionNode::size()` mutável após `discover()`).
- Preserva os limites PDATA usando `ctx.scan.pdataSizes`.
- Protege os intervalos registrados de HELPERS e IMPORTS.
- Exclui também `scan.dataRegions`, evitando tratar dados/padding dentro de seções executáveis como novas funções.
- Só registra fragmentos com pelo menos uma instrução PPC completa (4 bytes), mantendo o limite final exclusivo.

Integração:
- `.github/workflows/android-codegen-check.yml` aplica o novo patch ao SDK após checkout de `bd833a2` e antes dos diagnósticos/compilação host.
- `scripts/check-android-sdk-build.sh` aplica o mesmo patch após `rexglue-sdk-bd833a2-veronicax.patch` e antes do patch Android/Bionic.
- O workflow inclui o patch e o script nos caminhos monitorados.

**Validação ainda pendente:** o patch foi versionado e integrado aos dois caminhos, mas ainda precisa passar por `git apply --check`, compilação host/codegen e compilação Android. A mudança não deve ser considerada validada até esses resultados. A resolução de destinos externos de jump tables também permanece como etapa separada; este patch evita que os intervalos protegidos sejam reclamados pelo GAP_FILL, mas não altera diretamente a política de resolução de saltos.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


Ajuste adicional de CI: o passo de aplicação do patch no workflow host usa agora o caminho absoluto `$GITHUB_WORKSPACE/patches/...`, pois o `git -C thirdparty/rexglue-sdk` muda o diretório de execução. Commit dessa correção: `b72f90d`. No momento da atualização, o endpoint de status do commit ainda não reportava checks; portanto não há resultado de aplicação/compilação a registrar.


## Auditoria do patch GAP_FILL — 2026-11-25

Foi feita conferência do patch contra os arquivos originais do SDK no commit fixado `bd833a2`:
- `src/codegen/phase_gapfill.cpp`: confirma que `gapFillCodeRegions()` possui `auto& scan = ctx.scan`, portanto o acesso a `scan.pdataSizes`, `scan.codeRegions` e `scan.dataRegions` é válido.
- `src/codegen/phase_scan.cpp`: confirma que `dataRegions` armazena pares `{início, fim}` (fim exclusivo), compatíveis com a subtração `second - first` usada no patch.
- `include/rex/codegen/config.h`: confirma `FunctionConfig::getSize(address)` e que `end` é exclusivo.
- `include/rex/codegen/function_node.h`: confirma `blocks()`, `Block::size` consumido pelo patch, `authority()` e `size()`.

A inspeção estática confirma que os símbolos e a convenção de intervalos usados pelo patch correspondem à revisão `bd833a2`. Isso **não substitui** o `git apply --check`, build C++ host, execução do codegen com o XEX privado nem build Android NDK.

Estado de CI: os commits de integração consultados não retornaram status/checks pelo conector disponível. A consulta de workflow runs disponível no conector retorna somente execuções disparadas por pull request; por isso, não foi possível confirmar por essa consulta se o push iniciou o workflow. O workflow mantém `workflow_dispatch` e gatilho `push` na branch `android-arm64` para os arquivos alterados.

Próximo passo técnico: obter a execução do workflow `Android host Codegen check` e examinar primeiro o resultado do passo `Apply VeronicaX codegen GAP_FILL fix to pinned SDK`; em seguida, revisar a compilação host/codegen e, separadamente, executar `scripts/check-android-sdk-build.sh` para Android ARM64.


## Correção do patch e resultado CI — 2026-11-25

A primeira validação real do workflow `Android host Codegen check` identificou erro de formato no patch, antes de compilar o SDK:
- Run #20: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45699303603
- Etapa: `Apply VeronicaX codegen GAP_FILL fix to pinned SDK`
- Erro: `corrupt patch ... rexglue-sdk-bd833a2-codegen-gapfill.patch:99`.

Causa identificada: contagens incorretas nos cabeçalhos dos hunks do diff. O patch foi corrigido em dois commits:
- `d6bd47f4a4e315d0bf8a66c9128c2a63f289cc56` — correção da contagem do segundo hunk.
- `448ef87b836766ab03d7c2a9e728999b8a1d47f4` — correção da contagem e posição do terceiro hunk (`@@ -128,25 +207,23 @@`).

A validação automática foi disparada novamente. Run #22 está em andamento: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45702372406. Até esta atualização, checkout do projeto, checkout do XEX privado e verificação/hash do XEX passaram; instalação das dependências ainda estava em andamento. O passo de aplicação do patch e a compilação host ainda não tinham sido executados, portanto não há confirmação de sucesso do patch corrigido nem de geração de código.

Importante: o run #21 foi disparado pelo commit intermediário `d6bd47f...`, antes da correção final do terceiro hunk. Usar o run #22 (commit `448ef87...`) como validação da versão final do patch.


## Resultado do Workflow #22 — GAP_FILL aplicado, codegen executado — 2026-11-25

Execução: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45702372406
Commit validado: `448ef87b836766ab03d7c2a9e728999b8a1d47f4`.

Resultados confirmados nos jobs/logs:
- Checkout do projeto, checkout e verificação/hash do XEX privado: sucesso.
- Aplicação do patch `rexglue-sdk-bd833a2-codegen-gapfill.patch`: sucesso.
- Inserção dos diagnósticos temporários: sucesso.
- Compilação do ReXGlue host codegen: sucesso.
- Execução do codegen no `Default.xex`: chegou às fases Register, Scan, Discover, GapFill, Merge e Validate, mas falhou na validação final.
- Permanecem 9 `UnresolvedCall`, nos destinos 0x829E2470, 0x82221830, 0x82B85AE8, 0x828A7E40, 0x829E2458 e 0x829E2244 (seis destinos distintos). Nos logs de Merge, todos aparecem com `target_owner=none` e `target_is_entry=false`.

Conclusão: o problema de formato do patch foi resolvido; a alteração é aplicada e o codegen compila. Porém, a primeira implementação de subtração de intervalos GAP_FILL **não reduziu os 9 unresolved**. Portanto, não considerar a correção funcional concluída e não avançar para APK. A próxima investigação deve rastrear por que esses seis destinos continuam sem proprietário após GapFill (incluindo se são código real, destinos de switch/jump table, ou lacunas fora dos code regions), e comparar com o run #16 anterior. Não mascarar os erros adicionando entradas arbitrárias ao manifesto.


## Resultado da validação do patch GAP_FILL corrigido — run #22 — 2026-11-25

Run #22: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45702372406

**Etapas aprovadas:**
- checkout do projeto e do XEX privado;
- verificação/hash do XEX;
- checkout do SDK fixado em `bd833a2`;
- aplicação do patch GAP_FILL corrigido (`git apply`);
- compilação do codegen host.

**Etapa que falhou:** execução do codegen/validação do `Default.xex`, não a aplicação do patch nem a compilação do SDK. O codegen chegou às fases Register, Scan, Discover, GapFill, Merge e Validate. A validação terminou com os mesmos 9 `UnresolvedCall` já observados no run #16: destinos `0x829E2470`, `0x82221830`, `0x82B85AE8`, `0x828A7E40`, `0x829E2458` e `0x829E2244` (alguns repetidos a partir de múltiplas chamadas). O log declara que esses destinos não pertencem a nenhuma função.

**Interpretação:** o patch agora é sintaticamente aplicável e o codegen compila, mas a primeira implementação de subtração de intervalos GAP_FILL não resolveu a cobertura dos nove saltos. Não declarar sucesso funcional. O próximo passo é rastrear, para cada destino, se ele está em `scan.codeRegions`, se foi excluído por `scan.dataRegions`, se cai num intervalo protegido CONFIG/PDATA ou se `splitRegionOnTerminators()`/as condições de registro o descartam. A correção deve ser baseada nesses dados e não em novas entradas arbitrárias de `functions.toml`/`gaps.toml`.

Nenhuma compilação APK Android foi iniciada. O SDK não foi alterado upstream; o patch permanece versionado no projeto.


## Diagnóstico dos destinos UnresolvedCall — leitura dos logs do run #22 — 2026-11-25

Foi extraído novamente o log completo do job `codegen` do run #22, incluindo os diagnósticos temporários inseridos no workflow. Evidências confirmadas:
- Os unresolved partem de funções `CONFIG` curtas, por exemplo: `0x829E21D0`, `0x829E21E0`, `0x829E2178`, `0x829E1D38`, `0x829E1D60`, `0x82B85AB0`, `0x82B85AA0`, `0x82B85A98` e `0x828A7D18`.
- Os destinos reportados permanecem sem proprietário no grafo após Merge (`target_owner=none`, `target_is_entry=false`).
- O dump de palavras PPC confirma que o destino `0x829E2244` está mapeado e contém a palavra `0x389D0010`; portanto, ao menos esse destino não é endereço não mapeado nem uma palavra zero/FF evidente.
- A configuração `config/gaps.toml` já contém entradas sequenciais para pequenos blocos CONFIG/GAPs próximos, incluindo `0x829E2178` até `0x829E2240`, e `0x82B85A98` até `0x82B85AB8`. Não adicionar entradas sem identificar o limite real do bloco e a razão da ausência do destino.

Inspeção do SDK pinned `bd833a2`:
- `phase_scan.cpp` constrói `scan.codeRegions` interrompendo regiões em palavras zero e constrói `scan.dataRegions` a partir de sequências de palavras zero/FF acima de `dataRegionThreshold`.
- `phase_discover.cpp` só descobre funções cujo endereço de entrada pertence a um `codeRegion`; para CONFIG, usa o tamanho explicitamente declarado (ou zero quando não há tamanho), e adiciona chamadas externas como funções DISCOVERED.
- `phase_gapfill.cpp` divide regiões por retornos e tail calls para callables conhecidos, depois tenta registrar cada segmento ainda não coberto.

Conclusão atual: já há evidência de bytes mapeados e de entradas CONFIG muito curtas imediatamente antes de alguns destinos; ainda não está provado se cada destino fica fora de `codeRegions`, dentro de `dataRegions`, ou se a segmentação/ownership do GapFill deixa um intervalo sem candidato. O próximo passo é instrumentar a fase Scan/GAP_FILL para imprimir, para cada destino, o intervalo `codeRegion` que o contém (ou ausência), se está em `dataRegions`, e os segmentos após `splitRegionOnTerminators()` antes/depois da subtração de intervalos protegidos. Não alterar `functions.toml`/`gaps.toml` até essa classificação.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Instrumentação direta de codeRegions/GAP_FILL — 2026-11-25

Foi adicionada uma etapa temporária no workflow `.github/workflows/android-codegen-check.yml` para classificar os seis destinos ainda não resolvidos diretamente dentro do SDK após aplicar o patch GAP_FILL:
- imprime para cada destino se está dentro de algum `scan.codeRegions`, com os limites do intervalo;
- imprime se está dentro de algum `scan.dataRegions`, com os limites do intervalo;
- imprime se já é entry point ou possui função proprietária no grafo antes do GAP_FILL;
- imprime qual região de código contém o destino antes de `splitRegionOnTerminators()`.

Commit que adicionou a instrumentação: `70b88394f8736f7175c4d291b30da05febad25e9`. O push na branch `android-arm64` deve iniciar o workflow automaticamente. Ainda não há resultado desta nova execução; aguardar o job e avaliar os registros `VX_REGION` e `VX_SEGMENT`. A instrumentação é diagnóstica e não altera o XEX, os manifestos ou a lógica de registro de funções.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Resultado do Workflow #23 — classificação dos seis destinos — 2026-11-25

Execução: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45723948720
Commit do checkout: `80908fdaa097c1b960fefdbaa2d1dd785d3bd884`.

Resultados confirmados nos logs:
- O job `codegen` concluiu com falha na etapa `Run VeronicaX codegen`; checkout, hash do XEX, aplicação do patch e compilação host passaram.
- Os seis destinos `0x829E2470`, `0x82221830`, `0x82B85AE8`, `0x828A7E40`, `0x829E2458` e `0x829E2244` estão em `scan.codeRegions` e fora de `scan.dataRegions`.
- Para todos os seis, o log anterior ao GAP_FILL registra `entry=false` e `owner=0`.
- Todos os seis aparecem dentro de uma região pai registrada por `VX_SEGMENT`; isso confirma apenas a região pai, não que cada destino pertença a um segmento final emitido por `splitRegionOnTerminators()`.
- Após Merge, os seis continuam sem proprietário; a validação termina com os mesmos 9 `UnresolvedCall`.

Conclusão: scanner/data classification não é a causa. A instrumentação atual não registra os limites de cada segmento final nem a decisão de registro/skip do GAP_FILL. Próxima alteração diagnóstica: imprimir segmentos reais retornados por `splitRegionOnTerminators()`, identificar qual segmento cobre cada destino, registrar o motivo de qualquer skip (entry point, função contendo o início, exception data), e verificar a propriedade do endereço logo após cada `graph.addFunction()` e após `discoverPendingFunctions()`/cleanup. Não alterar manifestos nem declarar correção até essa evidência.

Nenhuma compilação APK Android foi iniciada.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Instrumentação seguinte — limites dos segmentos GAP_FILL — 2026-11-25

Após o run #23, foi ajustada a etapa temporária `Add code-region and GAP_FILL target diagnostics` no workflow para imprimir também os limites exatos dos segmentos finais retornados por `splitRegionOnTerminators()` que contêm cada destino. O diagnóstico anterior só mostrava a região pai, o que não bastava para confirmar a cobertura real.

Commit: `c43b747ff1cfce666b91ad25e75bb7bf382b6f92`. O push na branch `android-arm64` dispara nova execução do workflow. Próximo passo: ler `VX_FINAL_SEGMENT` para saber se os destinos estão em segmentos finais ou se a segmentação os omite; então instrumentar o intervalo disponível após subtração/proteções e a propriedade após registro, se necessário.

O run #23 confirmou seis destinos em codeRegions e fora de dataRegions, com 9 unresolved persistentes. O XEX e os manifestos permanecem inalterados; nenhuma APK foi iniciada.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Resultado do Workflow #24 e próximo diagnóstico — 2026-11-26

Execução #24: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45733602281
Commit executado: `25ac7b30f92b6ec0c395ef4da3b09c4fe448725d`.

Resultados:
- Aplicação do patch e compilação host do codegen passaram; a etapa `Run VeronicaX codegen` falhou na validação final com os mesmos 9 `UnresolvedCall`.
- Os logs `VX_FINAL_SEGMENT` confirmam que os seis destinos estão dentro dos segmentos finais retornados por `splitRegionOnTerminators()`. Exemplos: `0x829E2470` no segmento `[0x829E1BC8,0x829E24E0)`; `0x82221830` em `[0x822214D0,0x82221870)`; `0x82B85AE8` em `[0x82B85A48,0x82B85AF8)`.
- Ainda não há log que prove que esses destinos foram cobertos por intervalos candidatos depois de `subtractProtectedRanges()`, nem qual condição impediu o registro.

Hipótese técnica prioritária: a subtração de intervalos deixa um candidato cujo início já está coberto por ownership/entry preexistente, e a condição atual do GAP_FILL descarta o candidato inteiro ao testar apenas `available.start`. Isso pode deixar um destino mais adiante sem função. É uma hipótese, não uma causa confirmada.

Nova instrumentação adicionada no workflow para cada destino dentro de segmento:
- imprimir todos os intervalos candidatos depois de `subtractProtectedRanges()`;
- indicar se cada candidato contém o destino;
- registrar se o início do candidato já é entry point ou tem proprietário;
- resumir se o destino ficou protegido/fora de todos os candidatos.

Commit da instrumentação: `b4bab4e6a5b7d2c81b739276252ca303c3195bde`. Aguardar o workflow correspondente e decidir a correção com base nos registros `VX_CANDIDATE`/ `VX_CANDIDATE_SUMMARY`.

Nenhum manifesto ou XEX foi alterado. Nenhuma APK foi iniciada.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Workflow #25 — resultado da subtração de intervalos protegidos (2026-11-26)

- Run #25: [45735738274](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45735738274), commit do workflow `b4bab4e6a5b7d2c81b739276252ca303c3195bde`.
- A compilação host do codegen passou; a execução do codegen falhou na validação, mantendo `UnresolvedCall (9)`.
- Para todos os seis destinos observados, o diagnóstico mostrou `protected_or_missing=true` após `subtractProtectedRanges(segment)`:
  - `0x82221830` no segmento `[0x822214D0,0x82221870)`.
  - `0x828A7E40` no segmento `[0x828A79EC,0x828A7E9C)`.
  - `0x829E2470`, `0x829E2458` e `0x829E2244` no segmento `[0x829E1BC8,0x829E24E0)`.
  - `0x82B85AE8` no segmento `[0x82B85A48,0x82B85AF8)`.
- Conclusão comprovada: os destinos sobrevivem ao scanner e ao split, mas são excluídos pela união/subtração de `protectedRanges`. Isso ainda não identifica qual função/bloco específico protege cada endereço.
- Próxima ação: instrumentar a construção de `protectedRanges` antes da ordenação/mesclagem, imprimindo para cada destino os intervalos brutos que o cobrem, sua origem (CONFIG, PDATA, HELPER, IMPORT, bloco descoberto ou data region), base da função e autoridade. Em seguida, instrumentar os intervalos mesclados que cobrem cada destino. Não remover proteção nem editar limites do manifesto até identificar a origem exata.
- Não houve geração de APK; codegen ainda não validou.

Local atualizado: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## Próxima instrumentação — origem dos intervalos protegidos (2026-11-26)

- Atualizado o workflow para identificar, antes da mesclagem de `protectedRanges`, quais intervalos brutos cobrem cada um dos seis destinos ainda sem resolução.
- Os novos registros `VX_PROTECT` informam tipo (CONFIG, PDATA, HELPER_IMPORT, BLOCK ou DATA), base da função, autoridade numérica e limites do intervalo.
- Os registros `VX_PROTECT_MERGED` mostram os intervalos resultantes da união que efetivamente exclui cada destino.
- A instrumentação não remove proteções nem altera o manifesto/XEX; é somente diagnóstico.
- Commit do workflow: `b4fc960fa8620a10b44ba20f816a5e53c27a9daa`. O push em `android-arm64` deve iniciar a próxima execução automaticamente.
- Próxima ação: obter os logs desse run e corrigir apenas a origem indevida que estiver comprovadamente cobrindo os destinos. Preservar proteções válidas de funções e dados.

Local: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, workflow `.github/workflows/android-codegen-check.yml` e continuidade `CONTINUATION.md` na raiz.


## Resultado do Workflow #26 — origem das proteções (2026-11-26)

- Execução #26: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45736987444
- Commit executado: `b4fc960fa8620a10b44ba20f816a5e53c27a9daa`.
- Checkout, validação do XEX, aplicação do patch e compilação host do codegen passaram; a etapa de execução/validação do codegen falhou com `UnresolvedCall (9)`.
- A instrumentação identificou intervalos brutos que cobrem os seis destinos. Para todos, há PDATA e blocos decodificados atribuídos a funções proprietárias; nenhum intervalo CONFIG, HELPER/IMPORT ou DATA apareceu cobrindo os destinos:
  - `0x829E2470`: PDATA da função `0x829E1BC8` em `[0x829E1BC8,0x829E24E0)`; blocos `[0x829E2460,0x829E24A4)` e `[0x829E2470,0x829E24A4)`.
  - `0x829E2458`: PDATA da função `0x829E1BC8`; bloco `[0x829E2440,0x829E2460)`.
  - `0x829E2244`: PDATA da função `0x829E1BC8`; blocos `[0x829E222C,0x829E2258)` e `[0x829E2244,0x829E2258)`.
  - `0x82221830`: PDATA da função `0x822214D0`; bloco `[0x82221828,0x82221870)`.
  - `0x82B85AE8`: PDATA da função `0x82B85A48`; bloco `[0x82B85ADC,0x82B85AF8)`.
  - `0x828A7E40`: PDATA da função `0x828A7970`; bloco `[0x828A7E3C,0x828A7E60)`.
- Os intervalos mesclados que excluem os destinos são: `[0x829E1AC8,0x829E2EB4)`, `[0x82221158,0x82221A00)`, `[0x82B859C8,0x82B85BFC)` e `[0x828A7970,0x828A82DC)`.
- O dump PPC ao redor dos destinos mostra instruções válidas e blocos internos de fluxo; por exemplo, `0x829E2470` contém `0x817D0038`, e `0x829E2244` contém `0x389D0010`. Esses destinos estão dentro de blocos já associados a funções PDATA, não são bytes sem mapeamento.

**Conclusão técnica:** a exclusão por `protectedRanges` é consequência de ownership PDATA/BLOCK já presente no grafo. Ainda não é seguro simplesmente retirar essas proteções: precisamos verificar por que o grafo/validador trata os destinos como chamadas sem função apesar de estarem dentro de blocos de funções PDATA (e se os destinos são verdadeiras entradas de função ou alvos internos de fluxo). O próximo passo é rastrear as chamadas que originam cada `UnresolvedCall` e confrontar os destinos com as fronteiras/entradas das funções PDATA, não expandir GAP_FILL por cima de código já pertencente a outra função.

Nenhum manifesto ou XEX foi alterado. Nenhuma APK foi gerada.

Local: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## Rastreamento das nove chamadas — destinos internos de PDATA (2026-11-26)

Fonte: logs completos do workflow #26, job `139632496727`:
https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45736987444

O diagnóstico `VX_GRAPH` identificou os chamadores CONFIG e confirmou que o grafo retorna `target_owner=none` e `target_is_entry=false` para cada destino. Os chamadores incluem:
- `0x829E21D0`, `0x829E1D60`, `0x829E1D38`, `0x829E21E0`, `0x829E2178`, `0x829E21B0`, `0x829E2230`, `0x829E2220`.
- `0x82221818`.
- `0x82B85AB0`, `0x82B85AA0`, `0x82B85A98`.
- `0x828A7D18`.
Os logs repetem os mesmos pares por etapas distintas; o total validado permanece 9 unresolved calls.

Os destinos estão cobertos por funções PDATA existentes, mas não são seus pontos de entrada:
- `0x829E2470` e `0x829E2458` pertencem ao intervalo PDATA `[0x829E1BC8,0x829E24E0)`.
- `0x829E2244` também está nesse intervalo.
- `0x82221830` pertence a `[0x822214D0,0x82221870)`.
- `0x82B85AE8` pertence a `[0x82B85A48,0x82B85AF8)`.
- `0x828A7E40` pertence a `[0x828A7970,0x828A82DC)`.

As instruções PPC nos destinos são instruções internas válidas (por exemplo, `0x829E2470: 817D0038`, `0x82221830: C0210070`, `0x82B85AE8: 93BE0000`, `0x828A7E40: 815F00E8`); não há evidência de que sejam inícios de funções convencionais. O ponto de chamada é um `bl` ou uma chamada de thunk CONFIG; o grafo só resolve chamadas para uma entrada conhecida ou label interno da mesma função, conforme documentação pública do SDK.

A documentação pública do ReXGlue descreve explicitamente “tail call to mid-function address” como causa possível de UnresolvedCall e recomenda corrigir a fronteira da função contenedora. Referência: https://git.tankantswebhosting.com/Seth/rexglue-sdk/wiki/Generated-Code-Structure e visão do pipeline https://git.tankantswebhosting.com/Seth/rexglue-sdk/wiki/Codegen-Pipeline-Overview. Isso é compatível com os logs, mas ainda precisamos decidir qual fronteira correta usar em cada PDATA; não se deve inventar seis novas entradas nem encolher PDATA sem inspecionar o fluxo de controle e os retornos.

**Próxima ação:** instrumentar a resolução de jumps no Merge para mostrar a regra de resolução aplicada a cada destino e a instrução PPC/site exato, e examinar os limites dos blocos/terminadores ao redor de cada destino. Determinar se são funções fragmentadas/outlined, tail-call para interior ou uma entrada omitida no registro. Só então corrigir o grafo ou o manifesto.

Nenhum XEX, manifesto ou limite PDATA foi alterado. Nenhuma APK foi gerada.

Local: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## Inspeção do resolvedor Merge no SDK bd833a2 — causa imediata identificada (2026-11-25)

Fonte consultada diretamente no repositório `rexglue/rexglue-sdk`, ref `bd833a2`:
- `src/codegen/function_graph.cpp` (SHA do blob `fc918bb2d0b170bb338b5f15197664d427e578ac`).
- `src/codegen/phase_merge.cpp` (SHA do blob `cc0ad39b5585e62b906d2f37902fceaa487bb6ec`).
- `src/codegen/phase_discover.cpp` (SHA do blob `1c735482a227d52375793f3dac1f9c04d1062b53`).

**Causa imediata confirmada no código:** `FunctionGraph::tryResolveFunction()` tenta resolver cada salto como label interno da própria função chamadora (`node->tryResolveAsInternalLabel(target)`), entrada exata (`getFunction(target)`) ou import. Não consulta a função proprietária do destino via `getFunctionContaining(target)`. O método `FunctionNode::tryResolveAsInternalLabel()` chama `containsAddress()` no próprio nó chamador. Portanto, um salto originado de CONFIG para endereço interno de uma função PDATA diferente não pode ser resolvido por nenhuma dessas regras, mesmo que o endereço esteja coberto por PDATA e por blocos decodificados de outra função.

A função `getFunctionContaining()` existe, mas é usada em outras rotinas; sua existência não implica que o resolvedor aceite chamadas para endereços internos de outro nó. `classifyTarget()` também só classifica como interno quando o destino pertence à função chamadora, não a outra função.

**O que isso explica:** os destinos dos nove unresolved estão cobertos por PDATA/BLOCK, mas não são entradas de função; os chamadores CONFIG são nós distintos e curtos. A falha observada é consistente com a lacuna de resolução entre nós. Isso identifica a razão imediata dos unresolved, mas não determina ainda a semântica correta de execução desses alvos: pode ser funclet/out-of-line case, código compartilhado ou uma fronteira de função omitida. Não criar wrapper nem classificar automaticamente qualquer destino interior como função sem confirmar o fluxo PPC.

**Próximo passo concreto:** instrumentar cada site e destino no XEX com a instrução PPC decodificada e contexto suficiente (opcode, LK/AA, destino relativo/absoluto, instruções antes/depois, bloco de origem e proprietário PDATA), e correlacionar com metadados de exceção/funclets e fronteiras PDATA. Se a análise confirmar que são funclets chamados por CONFIG, verificar o modelo de compartilhamento de registradores/stack do SDK antes de escolher uma correção. A correção deve ser específica e preservar a semântica de chamada/retorno; não remover `protectedRanges`, não usar `--force`, não alterar limites PDATA sem evidência.

Nenhuma alteração foi feita no SDK, patch, manifesto ou XEX nesta etapa. Nenhum workflow novo foi disparado e nenhuma APK foi gerada.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## Análise PPC dos destinos internos — workflow #26 (2026-11-26)

Run analisado: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45736987444 (job codegen, run ID 45736987444; falha na validação após codegen).

O log contém dump de palavras PPC em janela de ±0x100 bytes para os destinos. A inspeção dos sites CONFIG mostra que os saltos pendentes são instruções `b` (branch relativo incondicional, opcode primário 18) com LK=0 — não são `bl`. Exemplos extraídos do log:
- site `0x829E21D4`: word `0x4800029C`, destino `0x829E2470`.
- site `0x829E21EC`: word `0x4800026C`, destino `0x829E2458`.
- site `0x829E217C`: word `0x480000C8`, destino `0x829E2244`.
- site `0x82221824`: word `0x4800000C`, destino `0x82221830`.
- site `0x82B85AA4`: word `0x48000044`, destino `0x82B85AE8`.
- site `0x828A7D18`: o log de validação registra `b 0x828A7E40` a partir desse site; o word do site deve ser conferido no dump direcionado antes de fechar a análise dessa família.

LK=0 significa que o branch não grava uma nova LR. Portanto, estes são saltos de fluxo/tail branches para endereços interiores, e não chamadas normais com retorno. Isto é consistente com CONFIG trampolines/stubs que transferem execução para blocos internos de uma rotina PDATA, preservando o contexto de chamada e LR existente. Não prova, por si só, se cada alvo é um funclet ou um bloco compartilhado; o tratamento precisa preservar a mesma função de fluxo do PPC.

Os destinos internos têm palavras válidas. Por exemplo, `0x829E2470` contém `0x817D0038` (lwz r11,56(r29)); `0x829E2458` contém `0x7C7F1B78` (mr r31,r3); `0x829E2244` contém `0x389D0010` (addi r4,r29,16); `0x82221830` contém `0xC0210070` (lfs f1,112(r1)). Os endereços pertencem a blocos decodificados sob PDATA existente conforme os logs VX_PROTECT.

**Conclusão refinada:** a causa imediata permanece no resolvedor Merge que não representa branches sem LK para labels de outro FunctionNode. A correção provavelmente deve modelar esses destinos como referências de fluxo para bloco/label de outra função (ou unir/associar os blocos à função proprietária quando a semântica exigir), não como CallTarget de chamada normal. Antes de alterar o SDK, verificar o gerador de código e a representação de branches/tail calls: determinar se o branch sem LK pode emitir salto direto para label de outro nó sem criar epílogo/retorno, e como manter a execução dentro do mesmo contexto de registradores. Conferir separadamente a família de `0x828A7E40` e as demais instruções/site words restantes; não inferir todas apenas pelos quatro exemplos.

Nenhuma mudança no SDK, patches, XEX ou manifesto nesta etapa. Nenhum APK gerado. A análise veio do log do run #26, sem nova compilação.

Local atualizado: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, `CONTINUATION.md` na raiz.


## Emissão de branches inter-nó e runtime dispatch — 2026-11-26

Inspecionado no SDK pinned `bd833a2`:
- `src/codegen/builders/context.cpp`, função `BuilderContext::emit_conditional_branch`.
- `src/codegen/builders/control_flow.cpp`, função `build_b` (análise anterior).
- `src/codegen/builders/helpers.h`, helper `emitBranchWithBoundsCheck`.

Confirmação adicional:
- Branch condicional para `InternalLabel` emite goto local.
- Branch condicional para entrada de função/import emite chamada condicional seguida de `return`.
- Branch condicional para `Unknown` emite erro fatal condicional.
- Assim, endereço interior de outro FunctionNode não tem caminho de emissão válido.

Pesquisa complementar do runtime encontrou no SDK mais recente (commit `ebac1cf0d04bab0042a5dd6148b34ab3953e9c0d`) referências a `FunctionDispatcher`, cuja tabela associa endereços guest a ponteiros de funções recompiladas. Essa evidência é de versão posterior e **não foi tomada como prova do comportamento no commit pinned**. A implementação pinned de dispatcher ainda precisa ser aberta e comparada antes de escolher uma solução.

### Decisão técnica mantida
Não implementar dispatch dinâmico por guest PC, wrapper, chamada normal ou goto entre FunctionNodes sem comprovar que o runtime pinned suporta isso e preserva o mesmo PPCContext. Priorizar rastrear os limites/ownership de funções PDATA e o modelo de SEH funclets. Nenhuma alteração de código ou manifesto nesta etapa; nenhum workflow ou APK iniciado.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Auditoria do lookup de ownership PDATA e validação — 2026-11-26

Inspeção direta do SDK upstream na ref pinned bd833a2:
- src/codegen/function_graph.cpp
- include/rex/codegen/function_graph.h
- src/codegen/phase_validate.cpp
- src/codegen/phase_merge.cpp
- src/codegen/builders/context.cpp
- src/codegen/builders/control_flow.cpp
- include/rex/codegen/function_node.h

### Nova causa estrutural confirmada: lookup de função contendo endereço

FunctionGraph::getFunctionContaining(addr) usa functionsByBase_.upper_bound(addr), recua uma única posição e testa containsAddress(addr). Se a função de maior base anterior ao endereço não o contém, retorna nullptr sem procurar funções anteriores que possam cobrir o endereço. Em intervalos sobrepostos/aninhados, portanto, o lookup pode perder um PDATA owner válido.

Isto é relevante porque FunctionNode::containsAddress() usa limites globais e, para CONFIG/PDATA, aceita endereços dentro do tamanho declarado mesmo que nenhum bloco os cubra. Mas essa regra só é aplicada ao único candidato escolhido pelo lookup.

### Validação tem comentário de comportamento que não existe na emissão

Em phase_validate.cpp, o validador:
- aceita destino se estiver dentro dos blocos/limites do próprio nó;
- aceita entrada exata ou import;
- depois tenta getFunctionContaining(target);
- se encontra outro nó, considera o destino coberto e comenta que será tratado como tail call para label interno durante codegen.

Entretanto, FunctionGraph::classifyTarget() não classifica endereço interno de outro nó como InternalLabel nem Function; retorna Unknown. build_b() então cai no fallback de chamada/retorno. Branch condicional em emit_conditional_branch() trata Unknown como fatal. Não há implementação que converta esse alvo em label da função proprietária.

### SEH funclets: mecanismo existente, mas insuficiente sem ponto de entrada

FunctionGraph::markFuncletRegisterSharing() identifica faixas de handlers SEH e marca nós cujas bases ficam dentro dessas faixas com sharesRegisters=true. BuilderContext::emit_function_call() sincroniza registradores não voláteis localizados para PPCContext antes/depois de chamar um nó marcado.

Isso prova que o SDK tem uma convenção de chamadas para funclets SEH que compartilham registradores. Não prova que os seis destinos pendentes sejam funclets, nem permite chamar a entrada do nó quando o branch precisa começar num endereço interior. A semântica de branch LK=0 continua diferente de uma chamada comum.

### Caminho seguro de investigação

1. Corrigir/estudar o lookup de intervalos sobrepostos com teste unitário, verificando todos os candidatos anteriores e autoridade/ownership, sem mudar o comportamento de produção ainda.
2. Cruzar cada um dos seis destinos e seus PDATA ranges com ExceptionInfo::asSeh() e scopes/handlers; confirmar se algum destino coincide com início de funclet, handler ou bloco interior.
3. Localizar o mecanismo de execução por endereço guest no commit pinned (não usar APIs encontradas apenas em commits posteriores).
4. Só então desenhar representação/emit de tail branch para ponto interno, preservando contexto PPC e registradores compartilhados.

### Estado
Nenhum patch ou código do projeto foi alterado; nenhum workflow ou APK foi iniciado nesta etapa. O runtime dispatcher não foi localizado nos caminhos inicialmente tentados no commit pinned (404), portanto a hipótese de dispatch dinâmico permanece não comprovada.

Local: marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md.


## Continuação: implementação real de funclets e classificação de branches — 2026-11-26

Inspeção adicional do SDK pinned bd833a2, em src/codegen/function_graph.cpp e include/rex/codegen/function_types.h.

### Como o SDK reconhece funclets
FunctionGraph::markFuncletRegisterSharing() não usa heurística de leitura/escrita de registradores. Ele percorre ExceptionInfo dos nós proprietários:
- SEH: scope.handler e scope.filter;
- C++ EH: unwindMap.action e tryBlocks.handlers.handlerAddress.
Para cada endereço que coincide com uma entrada FunctionNode, coleta o intervalo [base,end). Depois marca como sharesRegisters os nós cujas bases ficam dentro desses intervalos, inclusive nós adicionais que compartilham o mesmo tail.

O comentário do próprio código explica que funclets executam no frame do proprietário, com registradores não voláteis ainda vivos. Para um funclet marcado, BuilderContext sincroniza registradores localizados para PPCContext antes/depois da chamada.

### Limitação decisiva
A marcação de funclet só funciona quando o handler/filter/action corresponde a uma entrada de FunctionNode já existente. Ela não cria uma entrada para um endereço interior arbitrário.

FunctionGraph::classifyTarget() confirma:
- import -> Import;
- entry point de outra função -> Function;
- endereço dentro da função chamadora -> InternalLabel;
- endereço interior de outra função -> Unknown.

Portanto, mesmo que um dos seis destinos pertença a uma faixa funclet, a classificação atual não oferece transferência para esse endereço interno. E chamar a base do funclet não equivale a saltar para o endereço interior apontado pelo PPC branch.

### Nova conclusão sobre lookup
O defeito de getFunctionContaining() permanece confirmado: upper_bound + apenas um candidato anterior não é lookup correto para intervalos sobrepostos se o candidato mais próximo não contiver o endereço. A correção precisa considerar candidatos anteriores, com regra determinística para escolher owner; não basta simplesmente retornar o primeiro intervalo encontrado.

### Próxima etapa técnica
- Obter os ExceptionInfo efetivos do relatório codegen do VeronicaX e cruzar handler/filter/action com os seis destinos e com as bases PDATA.
- Determinar se há PDATA sobrepostos e qual é o owner real de cada endereço.
- Criar teste unitário para lookup de intervalos aninhados/sobrepostos.
- Projetar um mecanismo de branch direto para label/endereço interno de outro node que mantenha o PPCContext. Não converter b LK=0 em chamada normal nem emitir goto C++ entre funções.

Nenhum patch de produção foi alterado nesta etapa; nenhum workflow ou APK foi iniciado.
Local: marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, CONTINUATION.md.


## Logs #26 reabertos: metadados reais de SEH/funclets — 2026-11-26

Reaberto o log integral do job `codegen` do workflow #26 (run `45736987444`, job `139632496727`) e cruzado com a implementação pinned `rexglue/rexglue-sdk@bd833a2`, especialmente `src/codegen/phase_register.cpp`.

### Evidência confirmada nos logs
Os seis destinos continuam cobertos por funções PDATA e blocos PPC decodificados:
- `0x829E2470`, `0x829E2458`, `0x829E2244` -> PDATA owner `0x829E1BC8`, faixa `[0x829E1BC8,0x829E24E0)`.
- `0x82221830` -> owner `0x822214D0`, faixa `[0x822214D0,0x82221870)`.
- `0x82B85AE8` -> owner `0x82B85A48`, faixa `[0x82B85A48,0x82B85AF8)`.
- `0x828A7E40` -> owner `0x828A7970`, faixa `[0x828A7970,0x828A82DC)`.

Os logs #26 não contêm dump dos objetos `ExceptionInfo` ou scopes. Portanto, não permitem afirmar se os seis destinos são handlers, filters, funclets ou apenas blocos internos dos PDATA owners.

### Como obter a evidência que falta
Em `phase_register.cpp`, PDATA é registrado após `parseExceptionInfo(binary, beginAddr)`, condicionado ao `ExceptionFlag` da entrada PDATA. O parser SEH lê cada entrada de scope como:
- `tryStart`
- `tryEnd`
- `filter`
- `handler`

Para `__finally`, handler é função separada; para `__except`, filter é função separada e handler fica inline. Os endereços de handlers/filters são adicionados a `discoveredFuncs`. A informação é anexada ao FunctionNode por `setFunctionExceptionInfo()`.

O próximo diagnóstico precisa ser inserido no ponto após o parse e antes de mover `exInfo->info` para o grafo, imprimindo para cada PDATA owner listado:
- `ExceptionFlag`, tipo SEH/C++ EH e presença/ausência de `exInfo`;
- para SEH, todos os scopes com `tryStart/tryEnd/filter/handler`;
- para C++ EH, todos os `unwindMap.action` e `tryBlocks.handlers.handlerAddress`;
- para cada um dos seis destinos, se coincide exatamente com handler/filter/action e se existe FunctionNode com essa base.

Isso separa de forma conclusiva funclets SEH/C++ EH de branches para blocos internos comuns. Não inferir funclet só pela proximidade ou pelo PDATA range.

### Lookup PDATA: impacto ainda não provado
O código pinned de `getFunctionContaining()` confirma que só testa o predecessor imediato de `upper_bound(addr)`. Em intervalos sobrepostos, isso pode retornar null mesmo existindo um PDATA owner anterior que contém o endereço. Os logs #26 provam os owners pelas faixas PDATA/blocos instrumentados, mas o lookup do grafo retornou `target_owner=none`; precisamos imprimir todos os candidatos anteriores (base, end, authority, containsAddress) para os seis destinos para identificar se há um predecessor mais novo que mascara o PDATA owner.

Não alterar o lookup de produção ainda. Primeiro criar teste unitário de intervalos sobrepostos/aninhados e definir regra de desempate por autoridade/ownership.

### Estado
Nenhum patch de produção foi alterado. Nenhum APK foi gerado. Próxima ação: adicionar diagnóstico temporário no registro PDATA e no lookup para coletar ExceptionInfo e todos os candidatos de ownership, executar novamente apenas o workflow de validação codegen e então decidir a correção mínima.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Instrumentação PDATA SEH/C++ EH adicionada ao workflow — 2026-11-26

Alterado somente o workflow de validação host para inserir diagnóstico temporário no SDK pinned durante o job, imediatamente após `parseExceptionInfo(binary, beginAddr)` em `src/codegen/phase_register.cpp`.

Novo diagnóstico:
- Para os seis PDATA owners de interesse, registra `ExceptionFlag`, sucesso/ausência de `exInfo`, presença de metadados e tipo SEH ou C++ EH.
- Se SEH: imprime cada scope com `tryStart`, `tryEnd`, `filter` e `handler`.
- Se C++ EH: imprime cada `unwindMap.action` e cada `tryBlocks.handlers.handlerAddress`.
- Para cada destino coberto pelo PDATA atualmente processado, percorre todos os `graph.functions()` e imprime todos os candidatos cujo `containsAddress(target)` é verdadeiro, com base, fim e autoridade. Isso permite enxergar sobreposições que o lookup predecessor-only pode esconder.

Commit do workflow: `d5ca4ea6496fbacf2f9f2603f1d73122ba0f4934`.
Arquivo: `.github/workflows/android-codegen-check.yml`.

A consulta disponível de runs por commit não retornou execuções (o wrapper consultado filtra runs disparados por pull request); portanto, ainda não há ID/resultado de execução confirmado nesta etapa. Não afirmar que os novos logs já foram produzidos. Nenhum patch de produção foi alterado e nenhum APK foi gerado.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## Resultado do workflow #27 — falha na compilação da instrumentação (2026-11-26)

Run: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45871103805
- Run ID: 45871103805; job `codegen`, job ID `140086426919`.
- Commit testado: `d5ca4ea6496fbacf2f9f2603f1d73122ba0f4934` (branch `android-arm64`).
- Checkout do projeto e do XEX privado, validação do hash, aplicação do patch GAP_FILL e os três passos de instrumentação: sucesso.
- A compilação parou em `src/codegen/phase_register.cpp`, antes de executar o codegen do XEX. Portanto, nenhum log `VX_EH_*` ou `VX_OWNER_CANDIDATE` foi produzido como resultado de execução; as ocorrências desses nomes no log são apenas o script de instrumentação sendo impresso.
- Erro exato: `non-const reference cannot bind to bit-field 'ExceptionFlag'`, na chamada `REXCODEGEN_WARN(..., fn.ExceptionFlag, ...)`, linha 625. O bit-field não pode ser encaminhado diretamente ao parâmetro de referência não-const usado pelo logger/formatação.
- Correção mínima: copiar `fn.ExceptionFlag` para uma variável local integral/booleana antes de passá-la ao logger (por exemplo, `const auto exceptionFlag = static_cast<uint32_t>(fn.ExceptionFlag);`) e registrar essa cópia. Não alterar o código de produção nem o comportamento do parser.
- Run #27 não validou nem invalidou os seis destinos; o diagnóstico de EH continua pendente porque a compilação não chegou a executá-lo.
- Nenhum APK foi produzido.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## Correção da instrumentação PDATA após workflow #27 (2026-11-26)

- Corrigido somente `.github/workflows/android-codegen-check.yml`: o step temporário agora copia `fn.ExceptionFlag` (bit-field) para `const auto exceptionFlag = static_cast<uint32_t>(fn.ExceptionFlag)` antes de passá-lo ao logger.
- Isso corrige o erro de compilação observado no run #27 sem alterar o SDK pinned, o parser, patches de produção ou a semântica do codegen.
- Commit: `507248c58aea840d873470d4882402c8ad7b9c01` na branch `android-arm64`.
- O push deve disparar novo workflow porque o caminho do workflow está incluído no filtro `paths`. A nova execução ainda precisa ser consultada; não assumir sucesso.
- Próximo passo: verificar o novo run; se compilar, coletar `VX_EH_*` e `VX_OWNER_CANDIDATE` para os seis destinos. Nenhum APK deve ser gerado nesta etapa.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.



## Resultado do workflow #28 — instrumentação compila, mas codegen ainda falha (2026-11-26)

Run: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45928052266
- Run ID: 45928052266; run number #28; job `codegen`, job ID `140273963453`.
- Commit testado: `507248c58aea840d873470d4882402c8ad7b9c01`, branch `android-arm64`.
- Checkout do projeto e do XEX privado, verificação do SHA-256, aplicação do patch GAP_FILL, inserção das instrumentações e compilação host do ReXGlue: sucesso.
- A cópia local de `fn.ExceptionFlag` corrigiu o erro de compilação do workflow #27.
- O codegen do `Default.xex` ainda falhou na validação com 9 `UnresolvedCall`, envolvendo os seis destinos: `0x829E2470`, `0x82221830`, `0x82B85AE8`, `0x828A7E40`, `0x829E2458` e `0x829E2244`.
- Os logs confirmam que os destinos continuam cobertos por faixas PDATA e blocos decodificados; porém o grafo retorna `target_owner=none` e `target_is_entry=false`.
- Importante: não aparecem registros de execução `VX_EH_OWNER`, `VX_EH_SEH`, `VX_EH_SCOPE`, `VX_EH_CXX`, `VX_EH_UNWIND`, `VX_EH_HANDLER` ou `VX_OWNER_CANDIDATE`. As ocorrências desses nomes no início do log são apenas o script de instrumentação sendo impresso. Assim, a hipótese de funclets SEH/C++ EH ainda não foi confirmada nem descartada.
- O resumo de candidatos continua indicando `protected_or_missing=true` para os seis destinos.
- Nenhuma correção de produção foi aplicada e nenhum APK foi gerado.

### Próximo passo técnico
Corrigir a instrumentação temporária para garantir que o diagnóstico de exceções seja emitido no ponto efetivamente executado para cada PDATA owner (sem depender de uma condição de seleção que não foi satisfeita). Adicionar também um diagnóstico independente do parse de EH: para cada um dos seis destinos, imprimir todos os `FunctionNode` de `graph.functions()` que contêm o endereço, incluindo base, fim, autoridade e resultado de `containsAddress`. Executar novamente apenas o workflow host de codegen. Não alterar `FunctionGraph`/builders nem gerar APK até obter esses dados e definir uma estratégia que preserve o branch PPC `b` sem link (PC guest, LR e registradores).
 
Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.



## Correção da instrumentação PDATA após workflow #28 — workflow #29 disparado (2026-11-26)

O log #28 não mostrou os diagnósticos porque a instrumentação anterior estava condicionada a `fn.ExceptionFlag` e à seleção de owners dentro daquele bloco. A ausência dos registros, portanto, não permitia concluir que o XEX não tivesse metadados EH.

Alterações feitas somente em `.github/workflows/android-codegen-check.yml`:
- A instrumentação foi movida para o ponto de registro de cada entrada PDATA, fora da condição `if (fn.ExceptionFlag)`.
- Para qualquer entrada PDATA que cubra um dos seis destinos, registra base, tamanho, ExceptionFlag, PrologLength e resultado de `parseExceptionInfo`.
- Quando houver metadados, registra SEH scopes ou C++ EH unwind/handlers.
- Depois de registrar todas as entradas PDATA, percorre todos os nós do grafo para cada um dos seis destinos e imprime todos os candidatos com base, fim e autoridade, além da contagem total. Essa varredura não depende do owner corrente nem do predecessor retornado por `getFunctionContaining()`.
- Nenhuma alteração foi feita no SDK de produção, no FunctionGraph, nos builders ou na semântica PPC.

Commits do workflow:
- `79a0b55ed4ffe036e51110bebad3b1ada758da01` — primeira revisão da instrumentação incondicional.
- `ea04b4cb355eb361f7baffd1e3d63e95fda92a11` — correção dos escapes de nova linha no script Python do workflow.

O push do commit final deve disparar o workflow #29. A execução e a compilação ainda precisam ser verificadas; não presumir que passaram. Próxima ação: consultar o run #29 e, se concluir, examinar os registros `VX_PDATA_ENTRY`, `VX_EH_*`, `VX_OWNER_CANDIDATE` e `VX_OWNER_SUMMARY`. Não gerar APK nem alterar código de produção antes desses resultados.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


### Execuções disparadas pela instrumentação corrigida

- Workflow #29 — run ID `45930293338`, commit `79a0b55ed4ffe036e51110bebad3b1ada758da01`: disparado, ainda em execução no momento da consulta.
- Workflow #30 — run ID `45930317555`, commit final `ea04b4cb355eb361f7baffd1e3d63e95fda92a11`: disparado, ainda em execução no momento da consulta. Este é o run que contém a correção dos escapes de nova linha e deve ser tratado como validação principal.
- Links: [#29](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45930293338) · [#30](https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45930317555).

Próxima ação: acompanhar principalmente o #30; se o script Python falhar ao localizar os pontos de inserção ou se a compilação C++ falhar, corrigir a instrumentação e repetir. Se passar, extrair os diagnósticos completos antes de qualquer mudança de produção.


## Workflow #30 — correção do heredoc duplicado (27/11/2026)
- Run #30: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45930317555 falhou na etapa de instrumentação, antes da compilação do SDK.
- Logs confirmaram que o script Python de PDATA foi executado com sucesso, mas havia um segundo terminador `PY` fora do heredoc, causando `PY: command not found` (exit 127).
- Corrigido somente `.github/workflows/android-codegen-check.yml`: removido o terminador duplicado.
- Commit: 217f0d7c57e449b3cf0b6fa70833c2cc045a1b7a.
- Nenhum código de produção ReXGlue/PPC foi alterado; nenhum APK foi gerado.
- Próximo passo: executar a workflow corrigida e coletar `VX_PDATA_ENTRY`, `VX_EH_*` e `VX_OWNER_*`.


## Workflow #31 — diagnóstico do segundo bit-field e correção (27/11/2026)
- Run #31: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45930656858 avançou até compilar 746/777 objetos; falhou em `phase_register.cpp` porque `fn.PrologLength` também é bit-field e não pode ser passado diretamente ao logger variádico.
- `fn.ExceptionFlag` já estava corrigido por cast; apliquei o mesmo tratamento a `fn.PrologLength` com `static_cast<uint32_t>(fn.PrologLength)` na instrumentação temporária do workflow.
- Commit da correção: de338bd26d4bfe400d70f8b2a9ca07023636173d.
- Nenhum código de produção PPC/ReXGlue foi alterado; nenhum APK foi gerado.
- Próximo passo: executar novamente, obter os registros `VX_PDATA_ENTRY`, `VX_EH_*` e `VX_OWNER_*`.


## Workflow #32 — diagnóstico conclusivo dos destinos internos

- Run: https://github.com/marcuscastrooutlok-web/Project-VeronicaX/actions/runs/45932269671
- Commit do workflow: `de338bd26d4bfe400d70f8b2a9ca07023636173d`
- Resultado: workflow concluído com falha na validação do codegen; compilação do host SDK passou.
- Diagnóstico PDATA para os seis destinos: todos têm `exception_flag=0`; `parseExceptionInfo` retornou `parsed=false` e `has_info=false`. Portanto, não há evidência de que sejam funclets SEH/C++.
- Depois do registro de PDATA, a enumeração independente de `graph.functions()` encontrou exatamente um FunctionNode contendo cada endereço (`authority=4`):
  - `0x829E2470` em `[0x829E1BC8,0x829E24E0)`
  - `0x829E2458` em `[0x829E1BC8,0x829E24E0)`
  - `0x829E2244` em `[0x829E1BC8,0x829E24E0)`
  - `0x82221830` em `[0x822214D0,0x82221870)`
  - `0x82B85AE8` em `[0x82B85A48,0x82B85AF8)`
  - `0x828A7E40` em `[0x828A7970,0x828A82DC)`
- O codegen ainda termina com `UnresolvedCall (9)`.
- Conclusão: os destinos são endereços internos de FunctionNodes existentes, não entradas PDATA independentes e não handlers identificados. A validação consegue reconhecer cobertura por um nó, mas a resolução de branches/chamadas não converte o destino interior em transferência válida. Investigar e corrigir a semântica de transferência entre FunctionNodes preservando PC/LR/contexto PPC; não transformar branch sem LK em chamada/retorno e não remover a validação.
- Nenhuma alteração de produção no SDK e nenhum APK foram feitos nesta etapa.

## Próxima etapa

Projetar uma representação segura para branch PPC sem LK para endereço interior de outro FunctionNode (ou segmentação/entrada de bloco que mantenha estado PPC), cobrindo todos os chamadores e destinos acima. Adicionar teste de regressão que prove preservação de PC, LR e registradores/contexto antes de habilitar a geração Android. Reexecutar a validação XEX antes de iniciar APK.


## Análise do mecanismo de transferência PPC (SDK bd833a2)

Arquivos revistos nesta etapa:
- `src/codegen/builders/control_flow.cpp`
- `src/codegen/builders/context.cpp`
- `src/codegen/function_graph.cpp`
- `include/rex/codegen/function_graph.h`
- `include/rex/codegen/function_node.h`
- `src/codegen/phase_validate.cpp`
- `src/codegen/codegen_writer.cpp`

Constatações:
- `classifyTarget()` classifica como `InternalLabel` apenas endereço dentro do caller; endereço interior de outro FunctionNode continua `Unknown`.
- `build_b()` usa `goto loc_target` para label local; para Function/Import usa chamada e `return`. Seu fallback `Unknown` também chama e retorna quando fora dos limites do caller — isso não preserva um branch PPC sem LK para um endereço interior.
- Branches condicionais têm caminho semelhante: Function/Import chama e retorna; Unknown gera fatal.
- `emit_function_call()` invoca a função gerada com `(ctx, base)`, mas não fornece um parâmetro de PC inicial. A localização de registradores não voláteis em variáveis locais é uma otimização por função; somente funclets marcados `sharesRegisters` recebem sincronização explícita de r14-r31.
- O writer emite cada FunctionNode como uma função C++ independente. Portanto, um `goto` C++ entre FunctionNodes não é possível.
- A validação aceita endereço coberto por outro FunctionNode, mas essa aceitação não fornece por si só um mecanismo de execução para o endereço interior.

Implicação de projeto:
- Não basta classificar destino interior como Function nem chamar a função proprietária: isso começa em `base()`, não no endereço PPC pedido.
- Não basta gerar `goto` entre funções, nem usar a chamada existente sem provar o estado de registradores locals/ctx e LR.
- Próxima investigação deve determinar como criar entradas de bloco/segmento com estado PPC totalmente materializado, ou como transformar as funções afetadas em uma unidade de emissão que permita transferência local. A solução precisa tratar branches condicionais e incondicionais, calls com LK e jump tables sem alterar a semântica de cada instrução.
- Nenhuma mudança de produção foi aplicada; nenhum APK foi gerado.


## Continuação — arquitetura de emissão e estado local por função

Revisão adicional de `src/codegen/codegen_writer.cpp` e `src/codegen/builders/context.cpp` no SDK fixado em `bd833a2`:

- `CodegenWriter::write()` coleta e ordena FunctionNodes e chama `fn->emitCpp(emitCtx)` separadamente para cada nó. Cada corpo é então escrito como função C++ própria nos arquivos `*_recomp.N.cpp`.
- As referências entre funções são emitidas como chamadas C++ `name(ctx, base)`; a assinatura atual não inclui endereço PPC inicial alternativo.
- `BuilderContext::emit_function_call()` usa `findCallTarget(base)` para obter a função ou import previamente resolvido. Para funções comuns, emite apenas `targetFn(ctx, base)`.
- A sincronização explícita de r14-r31 em `ctx` é específica para destino com `sharesRegisters()` (funclets); não é um protocolo geral de troca de contexto entre funções.
- Consequentemente, uma solução por dispatcher/entrada interior exige mais que adicionar um parâmetro PC: precisa também materializar/restaurar todos os registradores que o gerador mantém em variáveis locais, além de CSR/FPSCR e estado associado. Uma simples chamada para a função proprietária não garante equivalência.

Direção de investigação priorizada:
1. Verificar se é possível gerar uma função de bloco/entry wrapper que inicialize todas as variáveis locais a partir de PPCContext e escreva de volta o estado antes de transferências externas.
2. Alternativamente, agrupar nós relacionados em uma única unidade de controle com labels locais, sem criar gotos C++ entre funções.
3. Antes de implementar, identificar no código o conjunto exato de registradores localizados e o fluxo de sincronização de entrada/saída; adicionar testes para branch interior, branch condicional e retorno/call.

Sem mudanças de produção, sem workaround e sem APK nesta etapa.


## Inspeção do estado PPC localizado na emissão (SDK bd833a2)

Arquivos consultados diretamente em `rexglue/rexglue-sdk@bd833a2`:
- `src/codegen/builders/context.cpp`
- `src/codegen/builders/builder_context.h`
- `src/codegen/function_graph.cpp`
- `src/codegen/codegen_writer.cpp`

### Mapeamento exato de estado que pode sair de PPCContext

Em `BuilderContext::r/f/v/cr/ctr/xer/reserved()`, o SDK escolhe entre `ctx.*` e variáveis C++ locais conforme a configuração e marca os elementos utilizados em `RecompilerLocalVariables`:

- GPR: r0, r2, r11 e r12 podem virar locais por `nonArgumentRegistersAsLocalVariables`; r14–r31 podem virar locais por `nonVolatileRegistersAsLocalVariables`, exceto quando `fn.sharesRegisters()`.
- FPR: f0 pode virar local pela configuração de registradores não-argumento; f14–f31 podem virar locais pela configuração de não-voláteis, sujeito à mesma exceção.
- VMX: v32–v63 podem virar locais pela configuração de não-argumento; v14–v31 e v64–v127 podem virar locais pela configuração de não-voláteis.
- CR0–CR7 podem virar locais se `crRegistersAsLocalVariables` estiver habilitado.
- CTR, XER e reservation register podem virar locais por suas opções próprias.
- Temporários adicionais rastreados: `temp`, `vTemp`, `env` (PPCContext para setjmp), e `ea`.

O cabeçalho `builder_context.h` confirma que esses flags são registrados individualmente em `RecompilerLocalVariables`.

### Como os locais são emitidos

Em `FunctionNode::emitCpp()`, o SDK:
1. cria `RecompilerLocalVariables localVariables`;
2. gera o corpo usando os acessores acima;
3. declara no escopo da função somente os locais efetivamente usados;
4. as declarações observadas são inicializadas com `{{}}` (zero/default initialization), não com cópia automática dos campos correspondentes de `ctx`.

A sincronização especial de r14–r31 observada em `BuilderContext::emit_function_call()` continua restrita a chamadas para destinos `sharesRegisters()`. Não existe, nos trechos verificados, protocolo genérico de entrada/saída para todos os locais listados.

### Consequência técnica

Uma função de entrada alternativa que simplesmente invoque o corpo gerado com PC interior não pode presumir que os locais terão os valores PPC existentes no momento do branch: os locais nascem inicializados independentemente do contexto. Para preservar a semântica, seria necessário gerar um caminho explícito de importação/exportação de todo o estado efetivamente localizado (incluindo CR/FPR/VMX/CTR/XER e demais elementos usados), e tratar corretamente temporários e CSR/FPSCR. Isso reforça que uma simples chamada C++ ao proprietário não é uma correção válida.

### Decisão

- Não foi alterado o SDK, o patch de produção, `config/functions.toml` ou `config/gaps.toml`.
- Não foi disparado workflow e nenhum APK foi produzido.
- Próxima ação: revisar o trecho completo de `FunctionNode::emitCpp()` para mapear eventuais sincronizações/efeitos colaterais finais e examinar os testes existentes de `emitCpp`/tail branch. Depois escolher entre desativar localização de registradores apenas para o grupo de funções envolvido (se o contexto completo ficar coerente) ou criar suporte explícito a entradas de bloco com import/export de estado e testes PPC.


## Critério para teste de transferência usando PPCContext (SDK bd833a2)

Inspeção final de `src/codegen/builders/context.cpp` esclareceu a configuração que controla os registradores locais:

- `BuilderContext::r()`: GPRs r0, r2, r11 e r12 podem ser locais por `nonArgumentRegistersAsLocalVariables`; r14–r31 por `nonVolatileRegistersAsLocalVariables`, exceto em funções `sharesRegisters()`.
- `f()`: f0 pode ser local pela primeira opção; f14–f31 pela segunda.
- `v()`: v32–v63 podem ser locais pela primeira; v14–v31 e v64–v127 pela segunda.
- `cr()`, `ctr()`, `xer()` e `reserved()` possuem flags independentes: `crRegistersAsLocalVariables`, `ctrAsLocalVariable`, `xerAsLocalVariable` e `reservedRegisterAsLocalVariable`.
- `temp()`, `v_temp()`, `env()` e `ea()` são temporários internos rastreados, não aliases de registradores PPC persistentes.

A chamada especial para `sharesRegisters()` copia somente os GPRs r14–r31 que foram localizados; ela não é um mecanismo geral de transferência de estado para branches interiores.

### Hipótese experimental delimitada

Uma experiência reversível pode desabilitar, no codegen de teste, todas as opções de registradores PPC em variáveis locais (as duas opções GPR/FPR/VMX e os quatro flags independentes de CR/CTR/XER/reserved). Assim, instruções geradas acessariam o estado persistente por `ctx.*`, permitindo que uma transferência para outro corpo/função leia o mesmo PPCContext.

Isso ainda não prova que o branch interior será emitido corretamente: o gerador precisa também classificar o endereço interior como destino transferível e preservar o fluxo de controle sem transformar `b` em call/return. Temporários de instrução e estado CSR/FPSCR também precisam ser verificados no ponto de saída/entrada.

### Próxima implementação segura

1. Localizar a configuração efetiva usada pelo workflow e confirmar os nomes/valores dos flags no SDK fixado.
2. Criar um teste unitário isolado que desabilite os locais, gere duas funções com um branch de uma para o interior da outra e inspecione o C++ emitido.
3. Só depois implementar a transferência de controle para destino interior e adicionar teste para branch condicional, além do incondicional.
4. Executar codegen/validação antes de qualquer build Android.

Nenhuma opção foi alterada no projeto e nenhum workflow/APK foi iniciado nesta etapa.


## Configuração efetiva dos registradores locais — verificação concluída (SDK bd833a2)

Arquivos consultados diretamente no commit fixado:
- SDK: `include/rex/codegen/config.h` (blob `8200139a62d727f28389cfd0566d5fccfb57d8df`)
- SDK: `src/codegen/config.cpp` (blob `5da54a0d825a40ac25bd1c8e7f3a57127be6a679`)
- Projeto: `veronicax_manifest.toml`
- Projeto: `config/functions.toml`, `config/gaps.toml`, `config/switch_tables.toml`

### Resultado

1. O manifesto aponta explicitamente para três includes: `config/functions.toml`, `config/gaps.toml` e `config/switch_tables.toml`.
2. Nenhum desses três arquivos define opções de registradores locais ou flags equivalentes.
3. No SDK `bd833a2`, os campos de `RecompilerConfig` para localização de registradores são inicializados como `false`:
   - `ctrAsLocalVariable`
   - `xerAsLocalVariable`
   - `reservedRegisterAsLocalVariable`
   - `crRegistersAsLocalVariables`
   - `nonArgumentRegistersAsLocalVariables`
   - `nonVolatileRegistersAsLocalVariables`
4. O parser TOML só altera esses valores quando encontra as chaves correspondentes (`ctr_as_local`, `xer_as_local`, `reserved_as_local`, `cr_as_local`, `non_argument_as_local`, `non_volatile_as_local`). Como as três configurações atuais não contêm essas chaves, a execução atual já mantém esses registradores em `PPCContext` por padrão.

### Consequência para o diagnóstico

A hipótese anterior de que bastaria desabilitar as opções de registradores locais não explica o erro atual: essas opções já estão desabilitadas na configuração efetiva atual. Não adicionar flags redundantes nem modificar TOML por tentativa.

O bloqueio continua sendo a resolução/emissão de branches PPC para endereços interiores de outra FunctionNode. O próximo passo útil é construir um teste de codegen focado no caminho `Unknown`/branch interior, verificando a semântica de branch sem LK e a preservação do PPCContext; não iniciar build Android até esse teste passar.

Nenhuma configuração de produção foi modificada e nenhum workflow foi disparado nesta etapa.


## Testes existentes e confirmação do caminho que perde a semântica do branch (SDK bd833a2)

Arquivos examinados:
- `tests/unit/CMakeLists.txt`
- `tests/CMakeLists.txt`
- `tests/unit/codegen/codegen_writer_test.cpp`
- `src/codegen/function_graph.cpp`
- `src/codegen/builders/control_flow.cpp`
- `src/codegen/builders/builder_context.h`

### Infraestrutura disponível

- O SDK já compila testes unitários com Catch2 no alvo `unit_tests`.
- O teste `codegen_writer_test.cpp` possui fixture reutilizável (`WriterFixture`) que cria um `CodegenContext`, registra FunctionNodes, descobre blocos e valida o C++ emitido.
- Não há, no CMake de testes unitários atual, um arquivo de teste específico para branch PPC entre FunctionNodes; o teste existente de codegen writer é o ponto de entrada mais próximo.
- Os testes PPC adicionais estão em `tests/ppc` e são adicionados separadamente.

### Confirmação do defeito no caminho de emissão

Em `FunctionGraph::tryResolveAgainst()`, um salto pendente só é resolvido como tail call quando o destino é exatamente `newFunction->base()`. Destino interior não é resolvido ali.

Em `FunctionNode::tryResolveAsInternalLabel()`, o alvo só é aceito se estiver coberto pelos blocos da própria FunctionNode.

Em `build_b()`, o caso `TargetKind::Unknown`:
- emite `goto loc_X` somente se o destino estiver dentro dos limites da função atual;
- fora desses limites, emite `emit_function_call(target)` seguido de `return`.

Isso confirma o ponto crítico: para um branch PPC incondicional sem LK cujo destino seja interior de outra FunctionNode, o fallback atual tenta uma chamada comum, não uma transferência para o endereço interior. A chamada comum não inicia no PC de destino e altera o fluxo de controle do branch.

O cabeçalho de `BuilderContext::emit_conditional_branch()` também descreve o comportamento como branch intra-função ou chamada inter-função; ainda é necessário inspecionar a implementação e o tratamento de `b` condicional no mesmo teste.

### Próximo passo técnico delimitado

Adicionar teste de regressão isolado em `tests/unit/codegen` que:
1. construa duas FunctionNodes com blocos distintos e um branch do primeiro para um endereço interior do segundo;
2. verifique a classificação atual como `Unknown` e capture o C++ emitido;
3. falhe explicitamente se o branch sem LK for convertido em chamada comum + retorno;
4. em seguida, sirva de base para testar uma implementação de dispatcher/entrada interior que preserve PPCContext e o endereço de destino.

Antes de escrever a correção, precisamos inspecionar a implementação de `emit_conditional_branch()`, `classifyTarget()`, `FunctionNode::emitCpp()` e o pipeline de resolução/validação para determinar o ponto correto de extensão. Não alterar a produção com base apenas neste diagnóstico.

Nenhum arquivo de produção do SDK ou configuração do jogo foi alterado; nenhum workflow foi iniciado.


## Revisão direta do codegen no upstream correto — SDK bd833a2a

Acesso ao upstream foi recuperado usando o repositório correto `rexglue/rexglue-sdk` e o ref completo `bd833a2a` (o identificador abreviado `bd833a2` e o owner anterior não funcionaram no fetch da API).

Arquivos efetivamente consultados nesta etapa:
- `src/codegen/builders/context.cpp` — blob `f78e0d8fe89924e97e0ed3eaf10b688bd36478eb`.
- `src/codegen/builders/control_flow.cpp` — blob `26957fc249752341ec54f33f565b8db03ae84f5d`.
- `src/codegen/function_graph.cpp` — blob `fc918bb2d0b170bb338b5f15197664d427e578ac`.

### Confirmações concretas

1. `BuilderContext::emit_conditional_branch()` usa `graph().classifyTarget(target, base, false)`. Para `InternalLabel`, emite goto local. Para `Function/Import`, emite chamada condicionada seguida de return. Para `Unknown`, emite REX_FATAL condicionado. Portanto, o branch condicional não tem suporte a destino interior de outra FunctionNode.
2. `build_b()` confirma o fallback já identificado: `Unknown` dentro dos limites do caller vira goto; fora deles, chama `emit_function_call(target)` e retorna. Isso não preserva o endereço PPC interior nem a semântica de branch sem LK.
3. `BuilderContext::emit_function_call()` procura `CallTarget` pelo endereço da instrução atual (`base`). Para função comum emite `targetFn(ctx, base)`; a função é chamada a partir da sua entrada normal, sem parâmetro para PC interior.
4. `FunctionGraph::classifyTarget()` retorna `InternalLabel` apenas se o destino pertence ao caller; retorna `Function` somente para entrada exata registrada; endereço interior de outra função resulta em `Unknown`.
5. `FunctionGraph::tryResolveFunction()` tenta label interno na própria função, entrada exata registrada e import. Não há resolução de endereço interior de outra FunctionNode.
6. `getFunctionContaining()` usa o último base menor/igual ao endereço no índice ordenado e verifica apenas esse candidato; não percorre ranges sobrepostos/aninhados. Isso é uma questão separada a considerar em testes de ranges, mas não altera o diagnóstico confirmado dos seis destinos que já foram encontrados dentro de exatamente um nó.

### Decisão técnica imediata

O defeito está confirmado em ambos os caminhos, condicional e incondicional. Não aplicar ainda a solução de dispatcher nem mudar classificação para `Function`: a assinatura atual `targetFn(ctx, base)` não representa um PC inicial alternativo e a transferência precisa manter estado PPC e não retornar ao chamador como uma chamada comum.

Próxima ação: abrir o fixture `WriterFixture` em `tests/unit/codegen/codegen_writer_test.cpp` e as estruturas públicas de criação de FunctionNode/Block para construir um teste mínimo de branch a endereço interior; verificar também como os builders são despachados no teste. Só depois escrever teste que documente o comportamento defeituoso e desenhar uma API de transferência que preserve PC/LR/contexto. Nenhuma alteração de produção ou workflow Android nesta etapa.

Local do registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## Preparação do teste mínimo de branch para endereço interior — 28/11/2026

Revisão adicional do SDK upstream `rexglue/rexglue-sdk@bd833a2a`:

- `tests/unit/codegen/codegen_writer_test.cpp` (blob `9b4b90c513fb4ebb2773bddbbec3f4ad23cf60ee`) contém `WriterFixture`: carrega binário big-endian sintético em `TestModule`, cria `CodegenContext`, registra funções e usa `FunctionNode::discover()`/ `seal()` antes de executar `CodegenWriter`.
- `include/rex/codegen/function_node.h` (blob `569acf295fb6ea316552c95c49ff736551514f9c`) confirma que `discover()` recebe blocos, ponteiros de instrução PPC decodificadas e labels; `emitCpp()` exige nó sealed.
- `include/rex/codegen/function_graph.h` (blob `c64271bbb92e128e14b52b9f414dcfba800337b5`) expõe `addBlockToFunction()`, `addLabelToFunction()`, `addUnresolvedJumpToFunction()` e `classifyTarget()`.
- `include/rex/codegen/function_types.h` (blob `8c6772dff13f17420a3ff93e6cd2d1230d52c0dd`) define `TargetKind::{InternalLabel, Function, Import, Unknown}`.
- `include/rex/codegen/test_support.h` (blob `afeba305a60e89164826e58f33f847522b55c5c2`) oferece `TestModule` e `AnalyzeTestBinary()`, este último documentado como helper para símbolos de teste e descoberta de funções.

### Limite encontrado para o teste

O fixture atual usa apenas instruções `blr` sintéticas e não oferece um método direto para fabricar `ppc::Instruction` já decodificada. O caminho mais seguro é reutilizar `AnalyzeTestBinary()` com um binário PPC mínimo e símbolos de função, se o helper efetivamente decodificar branches e registrar as arestas necessárias; caso contrário, construir a instrução pelo decoder público usado pelo analyzer. Não inserir ponteiros artificiais nem assumir layout interno de `Instruction`.

### Casos de teste definidos

1. Duas funções: origem com `b` para um endereço interior da função destino. Confirmar a classificação `Unknown` atual e garantir que a emissão não seja aceita como uma chamada comum à entrada.
2. Mesmo cenário com `bc`: confirmar que o caminho atual gera o erro de branch não resolvido, não uma transferência.
3. Caso de controle: branch para entrada exata de outra função continua sendo tail call; branch para label dentro da mesma função continua sendo goto local.

O teste deve ser uma caracterização do defeito primeiro; a correção posterior deve alterar a expectativa para a nova semântica e provar PC inicial correto, LR inalterado em `b/bc` sem LK, e PPCContext preservado. Ainda não foi alterado nenhum arquivo do SDK nem disparado workflow. Próximo passo: examinar `AnalyzeTestBinary()` e os testes PPC existentes para descobrir o decoder público e montar o binário sintético mínimo sem criar instruções manualmente.

Local do registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, `CONTINUATION.md` na raiz.


## 2026-11-28 — decoder PPC e montagem de teste

- Revisado `rexglue/rexglue-sdk@bd833a2a`.
- `src/codegen/test_support.cpp` confirma que `AnalyzeTestBinary()` usa `decode_instruction(pc, raw)`, mas apenas registra funções sintéticas e arestas de `bl`; não monta blocos/instruções para o caso de branch interno.
- Decoder público encontrado em `src/codegen/ppc/instruction.h` / `instruction.cpp`: `rex::codegen::ppc::decode_instruction(uint32_t address, uint32_t code)`. Ele preenche `opcode`, `format` e `branch_target` para I-form e B-form.
- `FunctionNode::discover()` aceita vetores de `Block`, ponteiros para `ppc::Instruction` e labels. A fixture pode manter as instruções decodificadas em armazenamento estável e passar seus ponteiros.
- `tests/ppc/CMakeLists.txt` mostra pipeline de Assembly PPC: binutils próprios em `tools/binutils`, assembler big-endian e linker para binário em `0x82010000`. O diretório contém `asm/*.s`, gerados via `rexglue recompile-tests`.
- A tentativa de buscar arquivos individuais em `tests/ppc/asm` não funcionou porque o connector não lista diretórios; não foi feita alteração no SDK.
- Próxima ação: buscar/listar nomes de arquivos ASM PPC por pesquisa de repositório ou usar diretamente uma fixture unitária com `decode_instruction` e `Block`. Montar duas FunctionNodes, com instruções em memória estável, para reproduzir `b` e `bc` para o endereço interior da segunda função; depois gerar C++ e verificar que não chama a entrada da função-alvo nem falha com `REX_FATAL`.
- Controles obrigatórios: branch para entrada exata continua tail call; branch para label dentro da mesma função continua goto local.
- Nenhuma alteração de produção e nenhuma compilação Android iniciada.


## 2026-11-28 — detalhe do decoder e limites da fixture

- Inspecionado `src/codegen/test_support.cpp`: `AnalyzeTestBinary` registra nós com `discover({{fnAddr, fnSize}}, {}, {})`, sela imediatamente e faz segunda varredura somente para `bl`. Não decodifica instruções para `FunctionNode::instructions()`, nem cria edges para `b/bc`.
- Confirmado em `src/codegen/ppc/instruction.h` e `src/codegen/ppc/instruction.cpp` que `decode_instruction(address, code)` retorna `ppc::Instruction` com `opcode`, `format` e `branch_target`.
- `Block` está definido em `include/rex/codegen/function_types.h`; `FunctionNode::discover` recebe vetor de ponteiros para `ppc::Instruction`. A fixture pode manter objetos decodificados em vetor estável.
- Atenção: builder usa `ppc_insn` (GNU disassembler) como instrução atual, enquanto `ppc::Instruction` é a representação decodificada/cache. Não presumir que basta passar `ppc::Instruction` para emissão. O teste robusto deve passar pelo caminho normal de `FunctionNode::emitCpp`, com bytes PPC no `TestModule`, e não chamar builder diretamente.
- Fixture atual em `codegen_writer_test.cpp` cria funções com `blr` e sem instruções; não cobre geração de branch. Deve ser estendida para armazenar bytes PPC e acionar emissão normal.
- Nenhum arquivo do SDK foi alterado: o acesso disponível a `rexglue/rexglue-sdk@bd833a2a` nesta sessão é de leitura. Não modificar o projeto Android para mascarar o problema.
- Próximo passo: rastrear `FunctionNode::emitCpp` até a criação do `ppc_insn` e dispatcher; implementar teste com pipeline verdadeiro, ou preparar patch separado no fork gravável do SDK. Só então corrigir branch inter-função e executar testes unitários.
- Nenhuma compilação Android iniciada.


## 2026-11-28 — rastreamento da emissão real PPC (comparação do upstream atual)

Foi feita uma leitura direta do código acessível no branch padrão atual de `rexglue/rexglue-sdk`. Importante: esse conteúdo retornou blobs diferentes dos registrados para o SDK pinado `bd833a2a`; portanto, os achados abaixo são usados para localizar o caminho de teste, não para afirmar que o pin do projeto já contém essas mudanças.

### Caminho real de emissão localizado

- `FunctionNode::EmitCpp()` está implementado em `src/codegen/function_graph.cpp` no snapshot consultado.
- O método lê as palavras PPC diretamente de `ctx.binary.Translate(block.base)`, convertendo endianess com `memory::load<be_u32>()`.
- Para cada instrução, chama `Disassemble(data, 4, block_base, insn)`, que preenche o `ppc_insn` GNU usado pelo `BuilderContext`; em seguida, `ResolveID(insn)` e `DispatchInstruction(id, builder_ctx)` selecionam o builder.
- Portanto, a rota de teste mais fiel é exatamente a que já existe em `tests/unit/codegen/function_scanner_test.cpp`: `ScannerFixture` carrega palavras PPC big-endian em `StubModule`, cria `CodegenContext`, executa descoberta real de blocos e chama `FunctionNode::EmitCpp()` sobre os bytes originais. Não é necessário injetar manualmente `ppc_insn` nem chamar o builder diretamente.
- O arquivo já contém testes que geram branches reais (`b`, `bc`/beq), montam duas `FunctionNode`s, transferem `unresolved_jumps` para o grafo e verificam o C++ emitido. Isso é uma base mais adequada que o antigo `WriterFixture`, que só usa `blr`.

### Comportamento do branch confirmado no snapshot consultado

- `src/codegen/builder/control_flow.cpp`: `Build<PPC_INST_B>` classifica o destino; `InternalLabel` vira `goto`, `Function/Import` vira tail call ou call+return, e `Unknown` fora do chamador ainda cai em `EmitFunctionCall(target)` + `return`.
- O mesmo arquivo mostra os builders condicionais especializados usando `EmitConditionalBranch()`; os caminhos de branch para fora da função precisam ser cobertos por teste separado.
- `src/codegen/ppc/disasm.cpp` confirma que `Disassemble()` usa o decodificador GNU PowerPC big-endian e retorna a estrutura `ppc_insn` consumida pelo dispatcher.

### Próxima ação objetiva

1. Reabrir o ref completo do SDK fixado em `bd833a2a` (o fetch com o nome abreviado falhou; não substituir silenciosamente pelo branch padrão).
2. Comparar os arquivos `function_graph.cpp`, `function_scanner_test.cpp`, `builder/control_flow.cpp` e `builder_context` entre o pin e o snapshot atual.
3. No pin correto, criar os casos mínimos de caracterização usando `StubModule`/descoberta real e bytes big-endian: `b` para interior de outra função, `bc` para interior, branch para entrada exata e label interno. Verificar a semântica do destino, não apenas a presença de texto C++.
4. Não alterar código de produção, configurações do jogo ou disparar workflow Android até o teste estar executável e a estratégia de transferência de PC/estado estar definida.

Nenhuma alteração no SDK foi feita. Nenhum workflow foi disparado.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-11-28 — conexão GitHub restabelecida e branch verificada

- Autenticação do GitHub restabelecida com a conta correta: `marcuscastrooutlok-web`.
- Repositório confirmado: `marcuscastrooutlok-web/Project-VeronicaX`.
- Permissões retornadas pela API: `admin=true`, `push=true`, `pull=true`; portanto, a conta tem permissão de escrita no repositório.
- Branch de trabalho `android-arm64` localizada e acessível. Não foi usada a branch `master`.
- HEAD observado no momento da verificação: `1fd5bdeef4bcc7a83f9d7073386cc5acc660c9f9`.
- `CONTINUATION.md` foi lido na própria branch antes desta atualização; SHA do arquivo lido: `9c10e5afd246b04c58cad4b814d3036d438e8179`.
- A reconexão não alterou código-fonte, configurações, workflow ou artefatos. Nenhuma compilação foi disparada.
- O trabalho técnico continua no ponto documentado acima: preparar testes de regressão para branches PPC `b` e `bc` com destino ao interior de outra `FunctionNode`, usando o caminho real de emissão. A comparação com o snapshot atual do SDK serve apenas como orientação; ainda é necessário confirmar o caminho no commit fixado `bd833a2a`.
- Próximo passo: retomar a inspeção/teste no SDK fixado, sem alterar configurações do jogo nem iniciar build Android antes de comprovar a correção.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-11-29 — descoberta do fixture de testes PPC (registro explícito)

A inspeção do SDK identificou um fixture de testes existente que permite reproduzir o fluxo real de descoberta e emissão de código PPC:

- Fixture: `ScannerFixture`.
- Arquivo localizado no snapshot consultado: `tests/unit/codegen/function_scanner_test.cpp`.
- O fixture monta palavras PowerPC em big-endian, carrega os bytes em um módulo de teste, cria o `CodegenContext` a partir de `BinaryView::FromModule()`, inicializa a decodificação e descobre os blocos.
- Os testes existentes registram funções, descobrem blocos, definem fallthroughs, selam os nós e chamam `EmitCpp()`. Também já cobrem branches para a entrada exata de outra função e preservação da condição em branch condicional.
- Isso oferece uma base adequada para adicionar testes de caracterização para branches `b` e `bc` cujo destino cai no interior de outra `FunctionNode`, além dos controles para chamada à entrada exata e salto para label local.
- Resultado esperado dos novos testes: provar que o branch para endereço interior não é convertido incorretamente em chamada para a entrada da função, não gera `REX_FATAL` no caso condicional e preserva a semântica de transferência e o estado PPC.
- Ressalva importante: o arquivo/fixture foi confirmado no snapshot upstream `880528c898c3b2ba5feb6d8869a5f53112fd1f95`; esse snapshot ainda não foi comprovado como idêntico ao SDK fixado pelo projeto (`bd833a2a`). Portanto, a existência e a forma exata do fixture precisam ser conferidas no commit fixado antes de implementar os testes.
- Nenhuma alteração no SDK, no código do jogo ou no workflow Android foi feita nesta etapa. Nenhuma compilação Android foi iniciada.

Próxima ação técnica: comparar o arquivo e as APIs do `ScannerFixture` no commit fixado `bd833a2a`; em seguida, criar primeiro os testes de caracterização no SDK, validar a semântica PPC e só então avaliar a correção de produção.


## 2026-11-29 — confirmação do fixture no SDK fixado bd833a2a

A comparação foi feita diretamente no repositório `rexglue/rexglue-sdk`, usando a referência fixada `bd833a2a`:

- A tentativa de buscar `tests/unit/codegen/function_scanner_test.cpp` nesse commit retornou 404. Portanto, o `ScannerFixture` descrito no registro anterior **não está presente no commit fixado**; ele pertence ao snapshot upstream mais recente `880528c898c3b2ba5feb6d8869a5f53112fd1f95`. Não usar esse fixture como se estivesse disponível na versão fixada.
- No commit fixado, existe `tests/unit/codegen/codegen_writer_test.cpp` (blob `9b4b90c513fb4ebb2773bddbbec3f4ad23cf60ee`).
- Esse arquivo contém `WriterFixture`, que cria bytes de teste, carrega-os em `TestModule`, constrói `CodegenContext` via `BinaryView::fromModule()`, registra `FunctionNode`s com blocos, sela os nós e chama `CodegenWriter::write()`. A emissão real de C++ é exercitada nesse caminho.
- Limitação atual: o binário sintético do fixture contém apenas `blr` (0x4E800020), uma instrução por função. Assim, ainda não caracteriza branches PPC.
- `tests/unit/CMakeLists.txt` inclui `codegen/codegen_writer_test.cpp`, mas não inclui `function_scanner_test.cpp` nem testes separados `function_graph_test.cpp`/`function_node_test.cpp` nesse commit.
- `include/rex/codegen/test_support.h` e `src/codegen/test_support.cpp` também existem, mas `AnalyzeTestBinary()` registra funções a partir de símbolos e varre apenas instruções `bl`; não é suficiente, sozinho, para testar os branches `b`/`bc`.
- A implementação de `FunctionNode::emitCpp()` no arquivo `src/codegen/function_graph.cpp` lê os bytes de cada bloco do `BinaryView`, chama `Disassemble()` e despacha o resultado para os builders. Portanto, o caminho do `WriterFixture` é uma base válida para criar testes de emissão com instruções PPC reais, desde que o binário sintético e os limites/blocos sejam preparados corretamente.
- Nenhuma alteração foi feita no SDK ou no projeto Android; nenhum workflow ou APK foi iniciado.

Próximo passo: estender o fixture de `codegen_writer_test.cpp` no próprio SDK para gerar casos controlados com `b` e `bc`, e observar o C++ emitido. Manter casos de controle para branch à entrada exata de outra função e label local. Antes de propor correção de produção, confirmar como o builder trata destino interior de outra função e qual mecanismo pode preservar o PC e o estado PPC.


## 2026-11-29 — desenho concreto dos testes de branch no SDK bd833a2a

A leitura integral dos trechos relevantes confirmou como montar os casos sem simular o builder manualmente:

- `FunctionNode::emitCpp()` percorre cada `Block`, obtém os bytes pelo `BinaryView`, decodifica cada instrução com `Disassemble(data, 4, blockBase, insn)` e chama `DispatchInstruction()` com um `BuilderContext` real.
- O `WriterFixture` de `tests/unit/codegen/codegen_writer_test.cpp` já cria o `TestModule`, `BinaryView`, `CodegenContext`, funções seladas e executa `CodegenWriter::write(false)`. A fixture pode ser generalizada para receber um vetor de palavras PPC big-endian e descrições de funções/blocos, em vez de apenas emitir `blr` em cada endereço.
- Codificação de teste proposta, com endereços relativos:
  - `b +4`, sem LK: palavra PPC `0x48000004`. Deve saltar do primeiro bloco para o endereço interior da segunda função, sem atualizar LR.
  - `beq +4`, sem LK: palavra PPC `0x40820004` (condição CR0.EQ). Deve preservar o teste condicional e transferir para o mesmo endereço interior quando a condição for verdadeira.
  - Controles: branch para entrada exata de função e branch para label dentro da própria função.
- Para cada caso, a asserção principal deve examinar o C++ gerado, não apenas o resultado de `classifyTarget()`: o caso interior não pode chamar a função pelo endereço-base, nem emitir `REX_FATAL`; o caso `bc` deve manter a condição. Os controles devem preservar o comportamento já esperado.
- Diagnóstico observado no código fixado:
  - `classifyTarget()` reconhece import, entrada exata de função e endereço dentro da própria função; um endereço interior de outra função cai em `TargetKind::Unknown`.
  - `build_b()`, nesse caso, chama `emit_function_call(target)` e retorna; `emit_function_call()` não encontra `CallTarget` e emite `REX_FATAL`.
  - `emit_conditional_branch()`, para `Unknown`, emite `REX_FATAL` sob a condição CR. Isso reproduz diretamente a falha sem confundir salto sem LK com chamada.
- A codificação e o plano acima são casos de teste propostos; ainda não foram compilados nem executados. O SDK `rexglue/rexglue-sdk` não foi alterado, e não foi criada uma cópia/fork para escrita nesta etapa.
- Nenhum arquivo de código do jogo foi alterado. Nenhum workflow Android ou APK foi iniciado.

Próxima etapa: preparar um patch de teste isolado para o repositório SDK correto (ou obter um fork de trabalho autorizado), executar somente os testes unitários de codegen e verificar as quatro classes de branch antes de propor qualquer alteração de produção.


## 2026-11-29 — testes de caracterização criados no fork do SDK

Foi localizado um fork gravável do SDK na conta correta e criada uma branch isolada para os testes:

- Fork: `marcuscastrooutlok-web/rexglue-sdk`.
- Branch: `test/ppc-interior-branch-targets`.
- Base exata: commit fixado `bd833a2a`.
- Arquivo alterado: `tests/unit/codegen/codegen_writer_test.cpp`.
- Commit dos testes: `319581c55c82e315c2c7d2d80d04914d272f09b9`.

O patch acrescenta uma fixture sintética com duas funções:
- Função de origem em `0x82000000`, com uma instrução de branch.
- Função de destino iniciando em `0x82000004`, com 8 bytes; o destino do branch é `0x82000008`, isto é, a segunda instrução, não a entrada da função.
- O binário é carregado como bytes big-endian e a geração passa por `CodegenWriter::write(true)`, exercitando a emissão real de C++.

Dois testes de caracterização foram acrescentados:
- `b +8` (`0x48000008`), LK=0: verifica que a geração atual emite a mensagem de chamada não resolvida para o endereço interior, apesar de ser um branch sem link.
- `beq +8` (`0x40820008`), LK=0: verifica que a geração atual emite a mensagem de branch não resolvido para o mesmo endereço interior.

Esses testes registram o comportamento defeituoso atual como linha de base; **não representam ainda a correção esperada**. O passo seguinte será executar os testes unitários do SDK nesse branch, confirmar que os testes reproduzem o comportamento observado e então transformar as asserções em critérios para a correção semântica. A execução dos testes ainda não foi realizada. Nenhuma alteração de produção foi feita.

Não foi iniciado workflow Android nem compilação de APK. O repositório `Project-VeronicaX` continua sem alterações de código nesta etapa; este registro atualiza somente o documento de continuação.


## 2026-11-29 — tentativa de execução dos testes unitários: bloqueio de disparo

- Revisei os workflows presentes no fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.
- O workflow `.github/workflows/lint.yaml` executa verificação de formatação e testes Python, mas não configura nem compila `tests/unit/unit_tests`.
- O workflow `.github/workflows/build-linux-amd64.yaml` só é acionado por tags `v*` e chama o build reutilizável de distribuição; não executa o alvo de testes unitários.
- O workflow reutilizável `.github/workflows/_build-platform.yaml` configura e compila a instalação do SDK, mas não habilita explicitamente `REXGLUE_BUILD_TESTS` nem executa `ctest`/ `unit_tests`.
- As ações GitHub disponíveis nesta sessão permitem consultar arquivos e execuções e repetir jobs já existentes, mas não expõem a operação `workflow_dispatch` para iniciar um novo workflow de testes. Não existe execução unitária existente para repetir.
- Por isso, **os testes ainda não foram executados**. Não vou marcar como aprovados nem iniciar um build de distribuição/Android como substituto.
- O patch de testes permanece no fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, commit `319581c55c82e315c2c7d2d80d04914d272f09b9`.
- Nenhum código de produção foi alterado; nenhum APK/workflow Android foi iniciado.

Próxima ação necessária: habilitar um workflow dedicado de CI para a branch de teste (configurando `REXGLUE_BUILD_TESTS=ON`, compilando o alvo `unit_tests` e executando `ctest` ou o binário Catch2) ou dispará-lo manualmente pelo GitHub Actions. Só depois de resultado real devemos ajustar os testes ou avançar para a correção de produção.


## 2026-11-29 — workflow dedicado de testes unitários criado e disparado

No fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`:

- Criado `.github/workflows/ppc-codegen-unit-tests.yml`.
- O workflow possui gatilhos `workflow_dispatch`, `push` na branch de teste e `pull_request`.
- Configura o SDK com `REXGLUE_BUILD_TESTS=ON`, desativa Tracy/perf counters para reduzir dependências, compila o alvo `unit_tests` e executa `ctest --output-on-failure`.
- Commit do workflow: `9c65c6d772fc517704b01963d21df39165930353`.
- A criação do workflow disparou automaticamente a execução GitHub Actions #1: run ID `46297253396`.
- Job: `141453919636`, estado observado: `queued`. Portanto, a execução foi iniciada/encaminhada, mas ainda não há resultado de compilação ou testes. O resultado deverá ser consultado antes de qualquer conclusão.
- Link da execução: https://github.com/marcuscastrooutlok-web/rexglue-sdk/actions/runs/46297253396

O patch de caracterização permanece no mesmo branch, commit anterior `319581c55c82e315c2c7d2d80d04914d272f09b9`; o workflow está agora no HEAD `9c65c6d772fc517704b01963d21df39165930353`.

Nenhum workflow Android ou APK foi iniciado. Nenhuma correção de produção foi aplicada.


## 2026-11-29 — CI PPC codegen: primeira execução e correção do ambiente

- Repositório SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.
- Execução CI #1: https://github.com/marcuscastrooutlok-web/rexglue-sdk/actions/runs/46297253396 — falhou na etapa de dependências, antes de configurar/compilar os testes.
- Causa confirmada nos logs: Ubuntu 24.04 não encontra o pacote apt `vulkan-sdk` (exit code 100). Nenhuma conclusão sobre os testes PPC pode ser tirada dessa execução.
- Correção aplicada no workflow `.github/workflows/ppc-codegen-unit-tests.yml`: substituído `vulkan-sdk` por `libvulkan-dev`. Preset `linux-amd64` existe em `CMakePresets.json`; opção `REXGLUE_BUILD_TESTS` e alvo `unit_tests` foram confirmados em `CMakeLists.txt` e `tests/unit/CMakeLists.txt`.
- Os dois testes adicionados em `tests/unit/codegen/codegen_writer_test.cpp` são testes de caracterização do comportamento atual (esperam os diagnósticos unresolved), não uma correção funcional. Ainda precisam compilar e executar.
- Commit da correção do workflow: `d4976696b9da438530b5ffeb4bd873837aaef2ae`.
- Nenhuma compilação Android foi iniciada; o bloqueio de codegen continua aberto até validar os testes e implementar transferência de controle que preserve a semântica PPC.


## 2026-11-29 — CI PPC codegen: compilação dos testes concluída

- SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.
- Execução #2: https://github.com/marcuscastrooutlok-web/rexglue-sdk/actions/runs/46320417821 (commit `d4976696b9da438530b5ffeb4bd873837aaef2ae`).
- A correção de dependência (`vulkan-sdk` → `libvulkan-dev`) permitiu instalar pacotes, configurar CMake e compilar `unit_tests) com sucesso.
- CTest executou 218 testes: 212 passaram e 6 falharam. Falhas reportadas: calendário/FILETIME e round-trip de tempo (testes 4, 36, 67, 161), além de `Depfile escapes characters make treats as syntax` (teste 11) e mais uma falha de calendário no conjunto. Nenhuma dessas falhas é um dos dois novos testes PPC.
- Teste 153 passou: `Unconditional branch to another function's interior is currently unresolved`.
- Teste 154 passou: `Conditional branch to another function's interior is currently unresolved`.
- Conclusão: os testes caracterizam o bug de codegen e confirmam que os destinos interiores estão sendo classificados como unresolved. Isso ainda não implementa a correção semântica; próximos passos são isolar os testes de codegen no CI e implementar/testar uma transferência PPC de controle que mantenha o estado do contexto e não converta `b/bc` com LK=0 em chamada/retorno.
- Nenhuma compilação Android foi iniciada.


## 2026-11-30 — análise da arquitetura de emissão para branches PPC entre funções

Revisão feita diretamente no SDK pinado pelo projeto, `rexglue/rexglue-sdk@bd833a2a`, sem usar o snapshot upstream mais recente como substituto.

### Confirmações adicionais no código

- `FunctionNode::emitCpp()` emite cada nó como uma função C++ independente (`DEFINE_REX_FUNC`) e percorre somente os blocos pertencentes àquele nó.
- O `CodegenWriter::write()` coleta os nós e chama `emitCpp()` separadamente para cada função; não existe nesta etapa uma unidade de emissão compartilhada entre funções.
- `FunctionGraph::tryResolveFunction()` resolve saltos como label somente se o endereço estiver coberto pelos blocos do próprio nó; como função externa somente quando o destino é exatamente a base de outro nó; e como import. Endereço interior de outro nó continua sem resolução.
- `FunctionGraph::getFunctionContaining()` também não resolve genericamente o problema: consulta apenas o candidato de maior base anterior ao endereço e retorna-o se `containsAddress()` aceitar o endereço. Não é uma API de despacho para executar a partir de um PC interior.
- `FunctionGraph::absorbRegionIntoFunction()` apenas acrescenta um bloco ao nó escolhido. O método não remove nem transfere automaticamente a propriedade do bloco de outro nó, não resolve duplicação de emissão e não estabelece uma entrada alternativa.
- A fase `Merge` atualmente itera sobre saltos pendentes, tenta resolvê-los e sela funções; não executa uma fusão geral de nós para destinos interiores.
- O dispatcher runtime também não oferece solução pronta: `FunctionDispatcher::Execute(ThreadState*, address)` procura a função por endereço exato com `GetFunction(address)`; não há lookup de função contendo o PC nem parâmetro de PC inicial para entrar no meio do corpo gerado.

### Consequência para a correção

Não é seguro simplesmente absorver o bloco no chamador ou converter o branch em chamada. Isso pode duplicar instruções, perder uma entrada de função que também seja chamada por outros caminhos, ou alterar LR/retorno e o estado dos registradores. O dispatcher atual também não pode ser usado como trampolim para um endereço interior sem uma extensão explícita e sem definir como o código gerado retoma a execução naquele PC.

A correção de produção ainda não foi aplicada. A direção de arquitetura a avaliar é uma representação explícita de regiões/entradas de controle compartilhadas (ou mecanismo equivalente de execução por PC), com testes que demonstrem: (1) branch `b` LK=0 preserva LR e não retorna como chamada; (2) branch condicional `bc` mantém a condição; (3) o alvo interior pode continuar acessível por sua entrada própria quando aplicável; (4) blocos não são emitidos duas vezes de modo conflitante; e (5) registradores PPC e SEH não sofrem regressão.

### Estado e próximo passo

- Nenhuma alteração de produção no SDK.
- Nenhuma alteração em `config/functions.toml` ou `config/gaps.toml`.
- Nenhum workflow Android ou APK iniciado.
- Próximo passo técnico: verificar se o SDK já tem uma abstração reutilizável para dispatch por PC/continuations além de `FunctionDispatcher`; caso não exista, desenhar um patch mínimo de runtime + codegen e testes unitários sem implementar uma fusão de blocos insegura.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-11-30 — verificação de dispatcher por PC interior no SDK pinado

Inspecionados diretamente em `rexglue/rexglue-sdk@bd833a2a`:
- `include/rex/ppc/func.h`
- `include/rex/ppc/context.h`
- `include/rex/system/function_dispatcher.h`
- `src/system/function_dispatcher.cpp`
- `src/codegen/builders/control_flow.cpp`
- `src/codegen/codegen_writer.cpp`

### Resultado

- A assinatura de código recompilado `PPCFunc` é `void(PPCContext&, uint8_t* base)`; não recebe endereço/PC inicial nem retorna um PC de continuação.
- `FunctionDispatcher::Execute(ThreadState*, address)` faz `GetFunction(address)` exato e chama o ponteiro registrado. Não procura o bloco/função que contém o endereço e não existe parâmetro para começar a execução no meio do corpo.
- `PPCContext` preserva o estado dos registradores PPC, mas não implementa despacho/continuação de blocos por PC.
- O builder `build_b()` ainda trata destino desconhecido fora do chamador como chamada seguida de `return`; isso não preserva a semântica de branch LK=0. O builder condicional emite erro fatal para destino desconhecido.
- O writer gera cada `FunctionNode` como corpo C++ independente. Não há agrupamento/loop de blocos compartilhados no writer atual.

### Conclusão técnica

Não foi encontrada no commit pinado uma abstração existente que permita retomar diretamente um corpo recompilado em um endereço PPC interior. Registrar um bloco como `PPCFunc` comum não basta, pois a assinatura não transporta PC de entrada/continuação. A solução correta exigirá um contrato explícito de controle entre blocos (por exemplo, dispatch de blocos com estado PPC compartilhado e resultado/PC de próximo bloco), ou uma transformação equivalente comprovadamente semântica. Isso deve ser avaliado antes de tocar no runtime público e precisa contemplar branches condicionais, LR, chamadas, retornos, jump tables e SEH.

Nenhuma alteração de produção, configuração do jogo ou workflow Android foi feita. Nenhum APK foi iniciado.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-11-30 — detalhamento da emissão de blocos em FunctionNode

Inspecionada a implementação completa de `FunctionNode::emitCpp()` no SDK fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, arquivo `src/codegen/function_graph.cpp` (base do projeto: SDK pinado `bd833a2a`).

### Comportamento confirmado

- `FunctionNode::emitCpp()` gera uma única função C++ (`DEFINE_REX_FUNC`) para cada nó não-import.
- A primeira passagem percorre somente os blocos pertencentes ao nó e coleta alvos de `b`/`bc`, destinos de switch tables e hooks como labels locais.
- A segunda passagem percorre os mesmos blocos, decodifica cada instrução e chama `DispatchInstruction()` para emitir o corpo.
- Os labels são emitidos no corpo daquela função, antes da instrução cujo endereço coincide com o label. Não existe uma tabela global de labels que permita saltar diretamente para o corpo de outro `FunctionNode`.
- O `CodegenWriter::write()` chama `emitCpp()` separadamente para cada nó e grava os corpos em arquivos/partições de recompilação. Isso confirma que o writer não cria uma unidade comum de blocos entre funções.
- A emissão pode criar variáveis locais para registradores quando os flags correspondentes estão habilitados. Na configuração padrão já verificada, esses flags permanecem desativados; portanto, não se deve propor ativá-los como correção para o problema de destino interior. O desenho de controle deve continuar correto também para configurações que usem locals e para os caminhos de sincronização de registradores existentes.

### Implicação para o desenho

O destino de um branch interior a outro nó não pode ser resolvido com um simples `goto`: o label pertence a outro corpo C++ e não existe escopo compartilhado. Também não basta emitir uma chamada à função do nó de destino, porque a função é iniciada na sua base e o contrato atual não recebe o PC interior. Uma solução precisa explicitar como a execução chega ao bloco-alvo sem converter indevidamente um branch LK=0 em call/return e sem perder o estado PPC.

### Estado

- Esta etapa foi somente leitura; nenhum arquivo de produção do SDK foi alterado.
- Os dois testes PPC atuais continuam sendo testes de caracterização do bug, não testes de correção.
- Nenhum workflow Android ou APK foi iniciado.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-11-30 — requisitos do mecanismo de transferência entre blocos PPC

Nova revisão de `BuilderContext`, acesso a registradores e builders de fluxo de controle no SDK `rexglue/rexglue-sdk@bd833a2a`.

### Fatos confirmados

- `BuilderContext::r/f/v/cr/ctr/xer/reserved()` pode emitir acesso direto a `PPCContext` ou a variáveis locais, dependendo das flags da configuração.
- As flags de localização de registradores começam desativadas em `RecompilerConfig`. Na configuração padrão, os registradores PPC são acessados pelo `ctx`; porém o SDK também suporta configurações que criam cópias locais e exige sincronização específica para chamadas e SEH funclets.
- Além dos registradores, a emissão pode criar temporários locais (`temp`, `vTemp`, `env`, `ea`) e manter estado de geração como CSR. Portanto, mover execução entre blocos/funções precisa definir quais valores são persistentes, quais são transitórios e quando sincronizar/restaurar estado.
- `build_b()` trata destino interno como `goto`, destino de função/import como chamada seguida de retorno, e destino desconhecido externo também acaba em chamada seguida de retorno. O último caso é semanticamente incorreto para branch PPC `b` com LK=0.
- `build_bl()` define LR para endereço seguinte e chama a função-alvo; `blr` retorna da função C++ atual. A solução não pode confundir a semântica de `b`, `bl`, `blr` e branches condicionais.
- `build_bctr()` trata jump tables como switch local, chama funções em destinos reconhecidos e termina com `return`; sem jump table, usa despacho indireto e retorna. A nova arquitetura terá de cobrir também transferências indiretas.

### Avaliação preliminar (proposta, ainda não implementada)

Uma arquitetura baseada em blocos com PC explícito parece mais coerente do que tentar transformar endereços interiores em funções PPC comuns. O contrato teria de representar pelo menos:
1. endereço do próximo bloco/PC de convidado;
2. estado PPC compartilhado e preservado entre transferências;
3. distinção entre continuação local, branch externo sem link, chamada com link, retorno e destino indireto;
4. sincronização de registradores que estejam localizados em variáveis C++ antes de sair de um bloco;
5. tratamento de temporários/setjmp, CSR e SEH, sem presumir que todo estado auxiliar pode ser descartado em cada fronteira.

Uma implementação possível seria gerar funções de bloco que retornem um resultado de controle (por exemplo, próximo PC ou tipo de transferência) e um dispatcher que continue executando pelo PC. Isso é somente uma hipótese de desenho: ainda não foi provado que seja a menor mudança nem que se integre sem regressões ao dispatcher/runtime atual. Alternativa a comparar: agrupar blocos relacionados em uma unidade de emissão compartilhada com labels/dispatch central, mantendo funções C++ convencionais para chamadas e retornos reais.

### Testes necessários antes de adotar a proposta

- `b` LK=0 para bloco interior: não alterar LR e não retornar como chamada.
- `bc` tomado/não tomado para bloco interior: respeitar CR/CTR e selecionar PC correto.
- `bl`/retorno: gravar LR e retornar ao endereço PPC correto.
- `blr`, `bctr`, `bctrl` e jump tables.
- Persistência de GPR/FPR/VMX/CR/CTR/XER/reservation e sincronização das configurações com registradores locais.
- SEH funclets e compartilhamento de registradores.
- Bloco-alvo ainda alcançável por sua entrada normal, sem emissão duplicada ou ownership ambíguo.

### Estado

Nenhuma implementação de produção foi feita. Os testes PPC existentes continuam caracterizando o comportamento incorreto atual. Nenhum workflow Android ou APK foi iniciado.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-11-30 — propriedade dos blocos e viabilidade de agrupamento entre FunctionNodes

Inspecionados no fork do SDK `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, sobre a base `bd833a2a`: `include/rex/codegen/function_types.h` (Block); `include/rex/codegen/function_node.h`; `src/codegen/phase_discover.cpp`; `src/codegen/function_graph.cpp` (implementação de FunctionNode e emissão); `src/codegen/codegen_writer.cpp`.

### Descobertas

1. `Block` é apenas um intervalo `{base, size}`. Não possui ID global, ponteiro de owner, identificador de região compartilhada nem metadados de entrada alternativa.
2. `discoverFunction()` chama `discoverBlocks()` para um endereço de função e transfere o vetor de blocos retornado diretamente para aquele `FunctionNode` por `node->discover(...)`. A atribuição de propriedade ocorre por nó durante a descoberta.
3. `FunctionNode::discover()` guarda seus próprios blocos/instruções e aumenta `size_` até cobrir o maior fim de bloco. Não existe etapa que normalize ou deduplique globalmente a propriedade dos blocos entre nós diferentes.
4. `FunctionNode::containsAddress()` verifica os blocos do próprio nó (com exceções de range declarado para CONFIG/PDATA). Isso explica por que um destino coberto por bloco de outro nó não se torna label interno do chamador nem é automaticamente resolvido como destino executável.
5. `FunctionNode::seal()` ordena e combina blocos sobrepostos/adjacentes somente dentro do mesmo nó. Não transfere ownership nem coordena fusão com outro `FunctionNode`.
6. O writer emite cada nó separadamente e `Block` não contém um contrato para compartilhar o mesmo corpo de bloco por duas entradas.

### Impacto na comparação das arquiteturas

- **Agrupar nós em uma unidade C++ com `goto` compartilhado** não é uma alteração local do writer: seria necessário definir ownership global, resolver sobreposições/duplicações, manter entradas normais de cada função e preservar o contrato de chamadas/SEH. Mesmo na mesma unidade de tradução, `goto` não pode atravessar funções C++.
- **Dispatcher por PC/bloco** é a alternativa conceitualmente mais consistente com a ausência atual de ownership compartilhado: os blocos precisariam ser registrados uma única vez por endereço/intervalo, e o executor teria de selecionar o bloco pelo PC. Porém ainda exige um contrato de saída/continuação e sincronização de estado; não está pronto para implementação sem examinar os limites e efeitos colaterais dos builders.
- A simples expansão de um `FunctionNode` para incluir um bloco pertencente a outro nó não é segura: pode causar emissão duplicada e quebrar a entrada/uso independente do nó original.

### Decisão provisória

Não implementar fusão de nós nem `goto` cross-function. Manter dispatcher por PC como hipótese principal para protótipo, mas antes mapear exatamente quais blocos e instruções precisam sobreviver a uma fronteira de dispatch e verificar se os builders podem ser divididos sem perder temporários/CSR/SEH. Ainda não há evidência suficiente para declarar essa arquitetura como patch mínimo.

### Estado

Somente inspeção de código; nenhum arquivo de produção do SDK, configuração do jogo ou workflow Android foi alterado. Nenhum APK foi gerado. Os testes PPC continuam sendo caracterizações do bug atual.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.

## 2026-12-03 — análise dos builders e fronteiras seguras de dispatch

Inspecionados no fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, sobre o SDK pinado `bd833a2a`: `src/codegen/builders/control_flow.cpp`, `src/codegen/builders/context.cpp`, `src/codegen/builders/builder_context.h`, `src/codegen/function_graph.cpp` e `src/codegen/ppc/instruction.cpp`.

### Fluxo de controle confirmado

- `build_b()` emite `goto` para label interno; para destino Function/Import emite chamada e `return`; para Unknown fora do range da função também emite chamada e `return`. Esse fallback é o defeito semântico central para `b` LK=0: branch sem link está sendo modelado como tail-call.
- `emit_conditional_branch()` emite `goto` local para InternalLabel; para Function/Import gera chamada condicional seguida de `return`; para Unknown gera `REX_FATAL` apenas quando a condição é tomada. Portanto, o destino interior externo também não tem caminho de continuação.
- `build_bl()` grava `LR = base + 4` (exceto `skipLr`) e chama o destino; `blr` retorna da função C++ atual. `bctr` com jump table pode fazer `goto` local ou chamada/retorno; sem tabela usa chamada indireta seguida de retorno. `bctrl` grava LR e chama indiretamente; `bnectr` faz chamada condicional e retorna.
- `bdz`/`bdnz` e variantes delegam a `emitBranchWithBoundsCheck`; os builders de `bdzlr`/`bdnzlr` podem retornar conforme CTR. O suporte de dispatcher não pode cobrir somente `b` e `bc` ignorando branches por CTR/LR e indiretos.

### Estado que hoje vive fora do PPCContext

- `FunctionNode::emitCpp()` cria um único `CSRState` para o corpo emitido; ele é atualizado por builders e redefinido para `Unknown` ao emitir labels. Esse estado controla emissões de mudança de flush mode no FPSCR.
- `RecompilerLocalVariables` coleta variáveis C++ locais para GPR/FPR/VMX/CR/CTR/XER/reservation. A configuração padrão mantém várias flags de localização desativadas, mas o SDK permite ativá-las. `localizeNonVolatiles()` ainda depende de `fn.sharesRegisters()` para preservar o contrato de SEH funclets.
- Os helpers `temp()`, `v_temp()`, `env()` e `ea()` declaram temporários locais (`PPCRegister`, `PPCVRegister`, `PPCContext` e `uint32_t`). `setjmp` salva `ctx` em `env`, usa `temp` e pode restaurar o contexto após `longjmp`.
- `emit_function_call()` tem tratamento específico para funções `sharesRegisters()`: copia registradores não voláteis localizados para `ctx` antes do funclet e os recupera depois. Um salto de bloco não pode ser tratado como chamada genérica sem preservar essa regra.
- Mid-asm hooks podem produzir `return` ou `goto` para endereços configurados. SEH envolve o corpo gerado em `SEH_TRY/SEH_CATCH_ALL`, executa handlers `__finally` e helpers de restauração antes de relançar a exceção.

### Implicação para o protótipo

Um dispatcher por PC não pode simplesmente cortar o corpo em cada branch e retornar o PC: precisa definir persistência dos registradores localizados, temporários usados após o ponto de saída, `CSRState`, semântica setjmp/longjmp, hooks e escopo SEH. A alternativa mais segura para um primeiro protótipo é manter o estado arquitetural no `PPCContext` e impedir/localizar explicitamente apenas valores transitórios que cruzem fronteiras; porém isso exige análise de liveness/temporários e ainda não está implementado nem validado.

Não há evidência suficiente para afirmar que um dispatcher genérico por bloco seja um patch pequeno. O próximo recorte técnico deve ser um protótipo isolado de transferência `b` LK=0 e `bc` entre dois blocos sintéticos, com PC de continuação explícito e configuração de registradores locais desativada inicialmente; em seguida ampliar os testes para calls, LR/CTR, jump tables, hooks, setjmp/longjmp e SEH antes de integrar no writer/runtime.

### Estado

Somente inspeção; nenhum código de produção, configuração do jogo ou workflow Android foi alterado. Nenhum APK foi gerado. O bloqueio de codegen permanece aberto.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.

## 2026-12-03 — protótipo isolado de transferência PPC direta

No fork marcuscastrooutlok-web/rexglue-sdk, branch test/ppc-interior-branch-targets, foi criado um primeiro modelo isolado, ainda sem integração com o gerador ou runtime:

- Novo cabeçalho: include/rex/codegen/ppc/branch_transfer.h.
- Tipo BranchTransfer: registra nextPc, se LR deve ser escrito e o valor de LR.
- Função constexpr EvaluateBranchTransfer: representa b/bc com condição já avaliada. Para branch condicional não tomado, seleciona CIA+4; para branch tomado, seleciona o destino; LK determina a atualização de LR para CIA+4.
- Foram adicionados testes sintéticos para b LK=0 a destino interior, bc tomado e não tomado, e bc LK=1 não tomado.

### Limites importantes deste protótipo

Este é somente um modelo de semântica da transferência. Ainda não executa blocos PPC, não sincroniza registradores/temporários, não lida com chamadas/retornos indiretos, SEH ou CSR, e não foi conectado ao FunctionNode, writer ou dispatcher. Portanto, não corrige ainda os seis alvos interiores do jogo.

Commits no SDK:
- Cabeçalho do modelo: b3955e468e35dd971dc2994ccf89eb853af13e38
- Testes do modelo: 6ee40641efa12dfd7cfa125f7dd329d0bf5a321a

Nenhum build Android foi iniciado. A validação CI destes novos testes ainda precisa ser confirmada.

Local deste registro: repositório marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md na raiz.


## Atualização — protótipo PPC (2026-12-03)

No fork `marcuscastrooutlok-web/rexglue-sdk`, branch
`test/ppc-interior-branch-targets`, foram ajustadas a formatação do
cabeçalho `include/rex/codegen/ppc/branch_transfer.h` e do teste
`tests/unit/codegen/codegen_writer_test.cpp`, após o lint anterior apontar
falhas de clang-format.

Commits:
- `c2efadf8aa329b167ab1afb1dbea26cbefa9bcf8` — formatação do cabeçalho.
- `c25c153850ce9c5c910d2d83f965fceddd861f66` — formatação dos testes.

O resultado do CI para esses commits ainda não foi confirmado. A consulta
por execuções associadas ao commit final não retornou runs de evento push.
Portanto, não declarar o lint aprovado. Os testes PPC continuam sendo apenas
o modelo semântico isolado; ainda não existe execução/dispatch real de blocos
PPC interiores, nem integração ao runtime.

Próximo passo: obter uma execução verificável do workflow de lint/testes do
SDK e, em seguida, implementar um teste mínimo de execução/dispatch com PC
PPC explícito antes de integrar a mudança à geração de código.


## 2026-12-03 — auditoria dos workflows após os commits de formatação do protótipo PPC

Foi consultado o CI do fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, para o commit `c25c153850ce9c5c910d2d83f965fceddd861f66` (formatação dos testes), além do commit `c2efadf8aa329b167ab1afb1dbea26cbefa9bcf8` (formatação do cabeçalho).

### Resultado real do CI

- Workflow **Lint & Format Check**, execução #16: falhou no passo `clang-format --dry-run --Werror`. O log ainda aponta violações em `include/rex/codegen/ppc/branch_transfer.h` (linhas 27–31) e `tests/unit/codegen/codegen_writer_test.cpp` (linhas 53 e 348–378). Portanto, as correções de formatação anteriores não deixaram os arquivos aprovados pelo formatter usado no CI.
- Workflow **PPC codegen unit tests**, execução #6: compilação de `unit_tests` passou; a execução CTest terminou com 6 testes falhos entre 219. Os casos identificados no log são testes preexistentes de calendário/FILETIME e escaping de Depfile; não são os testes PPC adicionados.
- Os testes novos de caracterização do destino interior e do modelo `BranchTransfer` passaram nessa execução. Isso confirma apenas o modelo semântico e a reprodução do defeito atual, não uma transferência executável entre blocos.

### Correção de estado do registro anterior

A atualização anterior mencionava que os arquivos tinham sido formatados, mas isso não equivale a aprovação do CI. O resultado efetivo da execução #16 demonstra que ainda há violações. Não marcar lint nem a suíte completa como aprovados.

### Próxima ação objetiva

1. Aplicar o `clang-format` 20.1.8 exatamente aos dois arquivos indicados e confirmar localmente/por CI que o passo de formato passa.
2. Separar os 6 testes não relacionados que falham no ambiente Linux do CI e verificar se são regressões ou diferenças de plataforma/timezone; manter explícito que a suíte completa ainda não está verde.
3. Depois, evoluir o protótipo: substituir o teste que apenas espera a mensagem `Unresolved branch/call` por um teste executável com dois blocos PPC sintéticos e PC explícito, preservando o estado arquitetural. Só integrar ao writer/runtime após esse teste demonstrar a transferência real.

Nenhum código de produção do SDK foi alterado, nenhuma integração ao runtime foi feita e nenhum build Android/APK foi iniciado nesta etapa.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-03 — correção de formatação do protótipo PPC enviada para CI

Após consultar os logs do workflow Lint & Format Check #16, foram aplicadas correções nos pontos exatos apontados pelo `clang-format 20.1.8`:

- `include/rex/codegen/ppc/branch_transfer.h`: assinatura e inicializador do resultado ajustados.
- `tests/unit/codegen/codegen_writer_test.cpp`: chamada de leitura, declaração do TEST_CASE e inicializações de `transfer` ajustadas.

Commits enviados à branch `test/ppc-interior-branch-targets` do repositório `marcuscastrooutlok-web/rexglue-sdk`:
- Cabeçalho: `9ff136ad6adf88dcdff060267be10ba3511473c1`.
- Testes: `c90a56e35929f156efa8f25a47c1a9b350995fc1`.

CI iniciado pelo push:
- Lint & Format Check #17 — execução `47206731182`, ainda em andamento no momento deste registro.
- PPC codegen unit tests #7 — execução `47206731160`, ainda em andamento no momento deste registro.

Não declarar formatação aprovada nem testes aprovados até o resultado final dessas execuções. A próxima ação é consultar os resultados e, se a formatação passar, seguir para um teste de execução real entre dois blocos PPC. Nenhuma integração de produção ou compilação Android foi iniciada.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## 2026-12-03 — segunda correção de clang-format no protótipo PPC

A consulta ao workflow Lint & Format Check #18, disparado pelo commit `c90a56e35929f156efa8f25a47c1a9b350995fc1`, mostrou que os ajustes nos testes removeram todas as violações daquele arquivo. Restaram somente duas violações na assinatura de `EvaluateBranchTransfer`, em `include/rex/codegen/ppc/branch_transfer.h`.

A assinatura foi reformatada para manter os primeiros parâmetros na linha da declaração e alinhar a continuação conforme o estilo do repositório. Alteração enviada à branch `test/ppc-interior-branch-targets` do `marcuscastrooutlok-web/rexglue-sdk`:
- Commit: `e22afe0e03bca59cda7edd8cc2b3f9c60ef17742`.

Estado de validação no momento deste registro:
- Lint #18: falhou apenas pelas duas posições da assinatura acima; a correção foi enviada em novo commit, mas a execução de CI correspondente ainda não apareceu na consulta.
- PPC codegen unit tests #8 (run `47206736474`): build ainda em andamento; testes ainda não começaram.
- Nenhum resultado de teste deve ser declarado aprovado até a conclusão do workflow.

Próxima ação: consultar o CI do commit `e22afe0e03bca59cda7edd8cc2b3f9c60ef17742` e aguardar a conclusão dos testes PPC #8. Se o lint passar, avançar para o teste executável de transferência entre dois blocos; ainda não integrar ao runtime principal nem iniciar compilação Android.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## 2026-12-03 — resultado do CI #19/#9 e ajuste adicional de formatação

Os workflows disparados pelo commit `e22afe0e03bca59cda7edd8cc2b3f9c60ef17742` terminaram:

- Lint & Format Check #19: falhou por uma única violação restante em `include/rex/codegen/ppc/branch_transfer.h:27`.
- PPC codegen unit tests #9: compilação do binário de testes passou, mas a suíte terminou com 6 falhas entre 219 testes. As falhas listadas ocorreram em testes existentes de `core/chrono_test.cpp` e `codegen/output_stamp_test.cpp`; não foram falhas do novo modelo PPC.
- O teste novo `PPC branch transfer model preserves b and bc semantics` passou explicitamente (CTest #110).

Para corrigir a única violação de formatação restante, a assinatura de `EvaluateBranchTransfer` foi redividida após o segundo parâmetro. Commit enviado à branch `test/ppc-interior-branch-targets`: `b5bd09189daeb01e5c91b78c8f6ad2fa82ed3d08`. Os workflows deste commit foram acionados e ainda precisam ser consultados; não declarar lint aprovado até a confirmação.

Interpretação: o modelo isolado de transferência já passa seus testes direcionados, mas a suíte geral não está verde e ainda não existe teste de execução real de um bloco PPC interior conectado a outro bloco gerado. Não integrar ao runtime nem iniciar build Android nesta etapa.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## 2026-12-03 — terceiro ajuste de formatação PPC

O CI do commit `b5bd09189daeb01e5c91b78c8f6ad2fa82ed3d08` confirmou que o lint ainda apontava três posições na continuação da assinatura de `EvaluateBranchTransfer` em `include/rex/codegen/ppc/branch_transfer.h`. O teste direcionado `PPC branch transfer model preserves b and bc semantics` continuou passando; a compilação de `unit_tests` também passou, mas a execução da suíte permaneceu com 6 falhas preexistentes em `core/chrono_test.cpp` e `codegen/output_stamp_test.cpp` (213/219 aprovados).

Ajustei o alinhamento dos parâmetros para 48 colunas, conforme a configuração `.clang-format` (BasedOnStyle Google, AlignAfterOpenBracket: Align). Commit enviado à branch `test/ppc-interior-branch-targets`: `0f7dea753317b29093f962c6101045d6dcb9155b`. No momento do registro, os workflows para esse commit ainda não aparecem na consulta; lint e testes continuam pendentes de confirmação.

Não houve integração ao runtime nem build Android. O próximo passo é consultar o CI desse commit; se o lint passar, separar a investigação das seis falhas de ambiente/testes preexistentes e avançar para um teste executável real de dois blocos PPC.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## 2026-12-03 — quarta correção de clang-format no protótipo PPC

O log completo do job Format Check do SDK confirmou a versão exata usada no CI: clang-format 20.1.8, instalada a partir de scripts/requirements-dev.txt. No commit 0f7dea753317b29093f962c6101045d6dcb9155b, o formatter ainda apontava três posições no cabeçalho include/rex/codegen/ppc/branch_transfer.h.

Foi aplicada nova organização da assinatura e do inicializador de BranchTransfer:
- Commit no SDK: 02fe69f7df5ad4de2569ffcd8c3d8969baa8115e.
- Repositório: marcuscastrooutlok-web/rexglue-sdk.
- Branch: test/ppc-interior-branch-targets.
- Arquivo alterado: include/rex/codegen/ppc/branch_transfer.h.

A consulta de execuções associadas ao commit com evento push não retornou workflows. Portanto, a nova formatação ainda não está validada pelo CI. O ambiente local desta sessão também não dispõe de clang-format e não conseguiu instalar o pacote por falta de acesso à rede; não declarar aprovação local.

O teste PPC direcionado havia passado na execução anterior, mas a suíte geral continuava com 6 falhas em 219. Não há ainda execução real de blocos PPC interiores, integração ao writer/runtime ou APK.

Próxima ação: consultar as execuções do evento pull_request para o commit 02fe69f7df5ad4de2569ffcd8c3d8969baa8115e; se não houver workflow associado, verificar a configuração de gatilhos dos workflows e iniciar a validação pelo mecanismo permitido do próprio repositório. Depois do lint, avançar para o teste executável entre dois blocos sintéticos.

Local deste registro: marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md na raiz.


## 2026-12-03 — habilitado disparo manual do workflow de lint

Foi confirmado que o workflow `.github/workflows/lint.yaml` não tinha o evento `workflow_dispatch`; ele aceitava apenas `pull_request` e `push`. Para permitir uma tentativa de validação manual pelo GitHub Actions, o gatilho foi incluído sem alterar os jobs ou comandos de teste.

Commit:
- Repositório: `marcuscastrooutlok-web/rexglue-sdk`
- Branch: `test/ppc-interior-branch-targets`
- Arquivo: `.github/workflows/lint.yaml`
- Commit: `24e69ed24884cb616e4c0a8bd3325216b8bdc137`

O workflow de testes PPC já possuía `workflow_dispatch`; não foi alterado nesta etapa. A inclusão do gatilho não significa que os workflows foram executados nem que o lint passou. Também não prova que os pushes anteriores deixaram de disparar por falta desse gatilho: a consulta anterior apenas não encontrou execuções associadas aos SHAs consultados.

Próximo passo verificável: abrir GitHub Actions no fork, selecionar a branch `test/ppc-interior-branch-targets` e tentar executar manualmente os workflows **Lint & Format Check** e **PPC codegen unit tests**, se o GitHub disponibilizar a opção para essa branch. Registrar os IDs e resultados reais antes de alterar o modelo PPC.

Nenhum código de produção do SDK foi alterado; nenhum teste de execução real entre blocos PPC foi implementado; nenhum build Android ou APK foi produzido.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-03 — CI após habilitar workflow_dispatch e nova correção de formatação

O push do commit `24e69ed24884cb616e4c0a8bd3325216b8bdc137` acionou automaticamente os dois workflows da branch `test/ppc-interior-branch-targets` do SDK. Isso demonstra que os gatilhos `push` funcionam; a ausência anterior de runs não deve ser atribuída à falta de `workflow_dispatch`.

Resultados observados:
- **Lint & Format Check #23**, run `47227186224`: falhou no passo clang-format. O log do clang-format 20.1.8 apontou três violações restantes em `include/rex/codegen/ppc/branch_transfer.h` (linhas 27, 28 e 30). O arquivo de teste não apresentou novas violações neste run.
- **PPC codegen unit tests #13**, run `47227186275`: no momento da consulta, configuração passou e compilação de `unit_tests` estava em andamento; execução CTest ainda não havia começado. Resultado final pendente.

Nova tentativa de correção:
- Repositório: `marcuscastrooutlok-web/rexglue-sdk`
- Branch: `test/ppc-interior-branch-targets`
- Arquivo: `include/rex/codegen/ppc/branch_transfer.h`
- Commit: `f210c8a620014405996333e946d2485230f29ca3`
- Mudança: assinatura alinhada à coluna indicada pelo formatter e inicializador agregado substituído por atribuições explícitas aos campos de `BranchTransfer`, para eliminar o alinhamento multilinha do retorno.

A consulta inicial de runs para o commit `f210c8a620014405996333e946d2485230f29ca3` ainda não retornou execução; isso pode ser atraso de indexação e não é prova de que o workflow não será acionado. Aguardar e consultar novamente antes de concluir.

Nenhum código de produção/runtime foi integrado; nenhum teste real de dispatch entre blocos PPC foi implementado; nenhum build Android/APK foi produzido.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.



## 2026-12-03 — confirmação dos workflows após o commit f210c8a

Consulta concluída no repositório `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, para o commit `f210c8a620014405996333e946d2485230f29ca3`.

### Resultados confirmados

- **PPC codegen unit tests #14**, run `47227925620`: falhou.
  - A compilação do executável `unit_tests` passou.
  - O CTest executou 219 entradas; informou 97% e 6 falhas.
  - Cinco testes executados falharam: quatro casos de calendário/FILETIME em `tests/unit/core/chrono_test.cpp` (linhas 102, 148, 239 e 248) e o teste de escaping de Depfile em `tests/unit/codegen/output_stamp_test.cpp` (linha 216).
  - A entrada `ppc_tests_NOT_BUILT-b12d07c` foi marcada `Not Run`, indicando que o alvo separado de testes PPC não foi construído nessa configuração.
  - O teste isolado do modelo PPC, já presente na suíte unitária, não aparece entre os testes falhos. Isso não valida dispatch real entre blocos.
- **Lint & Format Check #24**, run `47227925784`: falhou no passo `Check C/C++ formatting`.
  - O log confirma clang-format 20.1.8.
  - A única violação apontada neste run é `include/rex/codegen/ppc/branch_transfer.h:27:49`.
  - Os testes PPC e lint ainda não estão aprovados.

### Interpretação e próxima ação

A compilação C++ dos testes passa, mas a suíte geral permanece bloqueada por falhas de calendário/FILETIME e Depfile, e o alvo PPC separado não foi construído. A correção de formatação do cabeçalho ainda não corresponde ao formato esperado pelo clang-format 20.1.8; não aplicar novo alinhamento por tentativa. O próximo passo é obter a saída formatada exata pelo clang-format 20.1.8 para esse cabeçalho, aplicar somente essa formatação e reexecutar o lint. Em paralelo, inspecionar as asserções e o ambiente dos cinco testes falhos, sem alterar código não relacionado até determinar a causa.

Commits e workflows:
- SDK commit validado: `f210c8a620014405996333e946d2485230f29ca3`.
- Lint #24: `47227925784`.
- PPC tests #14: `47227925620`.

Nenhuma integração ao FunctionNode, writer ou runtime foi realizada. Nenhum build Android ou APK foi produzido.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-03 — detalhamento das falhas da suíte PPC #14

A leitura das mensagens completas do CTest #14 (`47227925620`) refinou o diagnóstico anterior:

- Quatro falhas de calendário/FILETIME compartilham comportamento de conversão incorreto no limite do epoch NT (1601). Em `chrono_test.cpp`, o teste de decomposição do epoch NT obteve ano 2185/mês 7 em vez de 1601/1; as conversões envolvendo FILETIME zero produziram valores próximos de `0x028f5c28f5c28f5c` ou `0x028f5c28f5c279d0`, em vez de zero. Os testes envolvidos são:
  - `from_sys then to_sys round-trips for whole-second values` (linha 102; falha na asserção 109).
  - `calendar decomposition: NT epoch (1601-01-01)` (linha 148; falhas nas asserções 150 em diante).
  - `calendar recomposition: known dates produce correct FILETIMEs` (linha 239; falha na asserção 240).
  - `calendar recomposition: decompose then recompose round-trips` (linha 248; falha na asserção 253).
- O teste Depfile falha nas duas verificações de escaping de espaço e `#` em `output_stamp_test.cpp:227-228`; os nomes escapados esperados não aparecem no conteúdo gerado.
- O log também mostra que o teste PPC de modelo semântico continua passando, mas a entrada de CTest `ppc_tests_NOT_BUILT-b12d07c` está `Not Run`. Assim, não houve execução do alvo PPC separado nesse workflow.

### Próxima ação técnica delimitada

Antes de alterar qualquer código, buscar no SDK a implementação real de `WinSystemClock::from_sys/to_sys` e `WriteDepfile`, inspecionar os tipos/durações e reproduzir o problema com os mesmos valores do log. A evidência atual sugere defeitos de conversão/overflow no epoch NT e de escaping no gerador de depfile, mas ainda não identifica a causa exata; não aplicar correções presumidas. Para o lint, a única violação segue sendo a assinatura de `EvaluateBranchTransfer` na linha 27 do cabeçalho. O ambiente local desta sessão não possui clang-format, portanto a correção deve usar o formatter 20.1.8 em execução verificável do CI ou um ambiente que tenha exatamente essa versão.

Nenhum arquivo de produção foi alterado nesta etapa. Nenhuma integração PPC ao runtime nem build Android/APK foi realizada.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.



## 2026-12-03 — inspeção das falhas de chrono e Depfile no SDK

Inspecionados diretamente no fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`:
- `include/rex/chrono/chrono.h`
- `include/rex/codegen/output_stamp.h`
- `src/codegen/output_stamp.cpp`
- `tests/unit/core/chrono_test.cpp`
- `tests/unit/codegen/output_stamp_test.cpp`
- `.clang-format`

### Achados confirmados

**FILETIME / system_clock**
- `NtSystemClock::unix_epoch_delta()` retorna corretamente o deslocamento negativo entre 1970 e 1601; o teste de caracterização também espera explicitamente esse sinal.
- `to_sys()` converte o time_point de 100 ns diretamente para `std::chrono::system_clock::duration`; `from_sys()` faz a conversão inversa.
- Em plataformas Linux onde `system_clock::duration` usa nanossegundos assinados de 64 bits, datas anteriores a aproximadamente 1677 não cabem no intervalo representável. Converter o deslocamento de 1601 para nanossegundos pode transbordar. Isso explica o valor corrompido observado no CI.
- Portanto, não basta inverter o sinal do delta. A API que retorna `std::chrono::system_clock::time_point` não consegue representar 1601 nesse ambiente; será necessário decidir uma representação/conversão compatível (ou revisar a expectativa dos testes e o consumidor) antes de uma correção segura.
- Não foi alterado o código de produção nem os testes chrono.

**Depfile**
- `EscapeDepfilePath()` em `src/codegen/output_stamp.cpp` adiciona barra invertida antes de espaço e `#`.
- Em `tests/unit/codegen/output_stamp_test.cpp`, o teste contém literais C++ `"has\ space.toml"` e `"hash\#.toml"` com uma única barra no fonte; essas sequências não representam strings com barra invertida literal. Para procurar as barras geradas, os literais precisam usar `"has\\ space.toml"` e `"hash\\#.toml"`.
- Isso identifica um defeito no teste de escaping, mas ainda é necessário validar as regras completas de escaping Make (incluindo cifrão e barras invertidas) antes de modificar produção.

### Estado
- Nenhuma correção foi enviada ao SDK nesta etapa.
- Lint continua bloqueado pela formatação em `include/rex/codegen/ppc/branch_transfer.h:27`, conforme Lint #24.
- A suíte geral continua falhando nos casos de chrono e Depfile; o teste PPC de modelo semântico não demonstra dispatch real.
- Nenhuma integração ao FunctionNode/writer/runtime foi realizada; nenhum build Android/APK foi produzido.

### Próximas ações
1. Avaliar uma representação FILETIME que preserve o intervalo desde 1601 sem depender de `system_clock` em nanossegundos; revisar os consumidores que exigem `system_clock::time_point`.
2. Corrigir primeiro os literais do teste Depfile e acrescentar casos para cifrão e barra invertida; só alterar `EscapeDepfilePath()` se esses testes demonstrarem uma falha real de Make escaping.
3. Executar clang-format 20.1.8 pelo CI para obter a formatação exata do cabeçalho PPC, sem novos palpites de alinhamento.
4. Depois, repetir os workflows e avançar para um teste de dispatch executável entre blocos PPC somente com lint e validação pertinentes resolvidos.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-03 — correção do teste de escaping do Depfile

No fork `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, foi corrigido somente o teste `tests/unit/codegen/output_stamp_test.cpp`:
- Antes, os literais C++ usavam `"has\ space.toml"` e `"hash\#.toml"`, que não codificam uma barra invertida literal.
- Agora usam `"has\\ space.toml"` e `"hash\\#.toml"`, para procurar corretamente o escaping emitido por `EscapeDepfilePath()`.
- Commit: `dbba056efa6c37bb21ba65f07ad3855f601bb676`.

Validação CI: as consultas de workflows associadas ao SHA para eventos `push`, `pull_request` e `workflow_dispatch` não retornaram execuções. Portanto, a correção está commitada, mas **ainda não foi validada por CI**. Não declarar o teste Depfile aprovado.

Não foi alterado o código de produção de escaping. A análise de FILETIME continua em aberto: `system_clock::time_point` em nanossegundos não representa o ano 1601 no ambiente Linux de 64 bits; é necessário revisar os consumidores e escolher uma representação segura antes de modificar a API.

Próxima ação: confirmar que o teste Depfile corrigido compila e passa no CI; em seguida projetar a conversão de calendário diretamente em FILETIME/100 ns, evitando depender de `system_clock` para datas anteriores ao seu intervalo representável. A formatação do cabeçalho PPC e as falhas de CI anteriores permanecem pendentes.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — CI após o commit dbba056 (Depfile e validação PPC)

Consulta concluída no repositório `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, para o commit `dbba056efa6c37bb21ba65f07ad3855f601bb676`.

### Resultados confirmados

- **Lint & Format Check #25**, run `47234555024`, job `144710085312`: falhou em `Check C/C++ formatting`.
  - O log confirma clang-format 20.1.8.
  - A única violação continua em `include/rex/codegen/ppc/branch_transfer.h:27:49`, na continuação da assinatura de `EvaluateBranchTransfer`.
  - O teste `output_stamp_test.cpp` não foi apontado pelo lint.
- **PPC codegen unit tests #15**, run `47234555015`, job `144710084821`: compilação de `unit_tests` passou; execução CTest terminou com falha.
  - 219 entradas CTest; 98% reportado; 5 entradas falharam, contando uma entrada `Not Run`.
  - O teste Depfile corrigido não aparece mais entre as falhas: a correção dos literais em `dbba056` resolveu esse caso na execução observada.
  - Permanecem quatro testes falhos em `tests/unit/core/chrono_test.cpp`: conversão round-trip de `system_clock` (linha 109), decomposição do epoch NT 1601 (linhas 150–157), recomposição de datas/FILETIME (linha 240) e round-trip de decomposição/recomposição (linha 253).
  - A entrada `ppc_tests_NOT_BUILT-b12d07c` continua `Not Run`; o alvo separado `ppc_tests` não foi construído nessa configuração.
  - O executável de testes compilou com sucesso, mas a suíte não está verde.
- O teste isolado do modelo semântico PPC não foi listado como falho; isso não valida transferência/dispatch real entre blocos internos.

### Diagnóstico e próximos passos

1. O ajuste do teste Depfile está validado pelo CI desta execução; não alterar `EscapeDepfilePath()` sem evidência nova.
2. As quatro falhas restantes concentram-se no intervalo de datas FILETIME/epoch NT. A inspeção anterior já mostrou que `system_clock` em nanossegundos assinados não representa 1601; revisar primeiro os consumidores de `WinSystemClock::to_sys/from_sys` e o uso em `xboxkrnl_rtl.cpp`, antes de mudar API ou testes.
3. O lint ainda exige a formatação exata de clang-format 20.1.8 para a assinatura em `branch_transfer.h:27`. Não repetir alinhamentos manuais especulativos; obter a saída formatada exata usando a mesma versão do formatter.
4. Não integrar o protótipo a `FunctionNode`, writer ou runtime até resolver as falhas pertinentes e construir/executar o alvo PPC dedicado.
5. Nenhum build Android ou APK foi produzido nesta etapa.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — correção da representação de FILETIME e formatação PPC (CI pendente)

Inspeção direta no SDK marcuscastrooutlok-web/rexglue-sdk, branch test/ppc-interior-branch-targets, confirmou os consumidores reais de WinSystemClock::to_sys/from_sys:
- src/kernel/xboxkrnl/xboxkrnl_rtl.cpp::RtlTimeToTimeFields_entry converte FILETIME em system_clock::time_point para decompor calendário.
- RtlTimeFieldsToTime_entry reconstrói datas em system_clock::time_point antes de voltar a FILETIME.
- Os testes em tests/unit/core/chrono_test.cpp também usavam system_clock::time_point na recomposição.
- A precisão nanossegundos de system_clock em Linux não comporta o epoch NT de 1601; a conversão transborda antes de chegar à lógica de calendário.

### Alterações commitadas no SDK

Branch: test/ppc-interior-branch-targets.

1. include/rex/chrono/chrono.h
   - WinSystemClock::to_sys agora retorna std::chrono::sys_time<hundrednanoseconds>.
   - from_sys agora aceita sys_time<Duration> e converte para 100 ns antes de subtrair o delta do epoch.
   - A nova representação cobre 1601 sem depender do intervalo limitado do system_clock.
   - Commit: b9cf377ac782fa54aeabdce1b39236d26456b522.

2. tests/unit/core/chrono_test.cpp
   - A recomposição de calendário passou a usar sys_time<rex::chrono::hundrednanoseconds>, preservando a precisão do FILETIME.
   - Commit: 6bed5e2e12a639b93ee073fdf186621a0e12f3a5.

3. src/kernel/xboxkrnl/xboxkrnl_rtl.cpp
   - RtlTimeFieldsToTime_entry passou a montar o instante em sys_time<rex::chrono::hundrednanoseconds>; RtlTimeToTimeFields_entry já usa o tipo retornado por to_sys.
   - Commit: 7aa25371f65f67cd1febbe93f2aa923371f9a5dc.

4. include/rex/codegen/ppc/branch_transfer.h
   - Reorganizada a quebra de linha da assinatura EvaluateBranchTransfer para usar indentação de continuação de 4 espaços em vez do alinhamento manual anterior.
   - Commit: 007e85c644419e3e7c85ff9876c782c8a6c97f5d.

### Validação

- O CI do commit anterior dbba056efa6c37bb21ba65f07ad3855f601bb676 confirmou que o teste Depfile corrigido deixou de falhar.
- O CI dos novos commits ainda não apareceu na listagem consultada; não há aprovação de lint nem de testes para estas alterações.
- Próximo passo obrigatório: confirmar que os workflows foram disparados para o HEAD 007e85c644419e3e7c85ff9876c782c8a6c97f5d, examinar os resultados e corrigir eventuais erros de compilação/API antes de qualquer integração PPC.
- Não houve integração do protótipo a FunctionNode, writer ou runtime; não houve build Android nem APK.

Local deste registro: repositório marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md na raiz.


## 2026-12-04 — validação após a correção de FILETIME e diagnóstico de formatação

### Resultado do CI no SDK
Repositório: marcuscastrooutlok-web/rexglue-sdk, branch test/ppc-interior-branch-targets.

- PPC codegen unit tests #19, run 47238004629, commit 007e85c644419e3e7c85ff9876c782c8a6c97f5d: CTest reportou 99% de 219 testes; os quatro testes chrono anteriormente falhos passaram. A única entrada restante foi ppc_tests_NOT_BUILT-b12d07c (Not Run), pois o alvo dedicado ppc_tests não foi construído nessa configuração.
- Lint & Format Check #29, run 47238004761, mesmo commit: falhou. O log mostra formatação pendente em include/rex/codegen/ppc/branch_transfer.h (linhas 27-28) e include/rex/chrono/chrono.h (linha 80).
- Portanto, a alteração FILETIME corrigiu as falhas de calendário na bateria geral, mas lint ainda bloqueia e o alvo de testes PPC dedicado ainda não foi executado.

### Diagnóstico de formatação adicionado
Foi adicionado temporariamente ao workflow .github/workflows/lint.yaml um passo que executa clang-format 20.1.8 nos dois arquivos e imprime o diff formatado, para obter a formatação exata do runner sem adivinhar o alinhamento.
- Commit do diagnóstico: 266ef6444f8e101063d39534bf4c6d82ccb37564.
- A consulta por runs associadas a esse SHA ainda retornou zero execuções; portanto o diff ainda não foi coletado. Remover esse passo temporário depois de obter o diff.

### Próximos passos
1. Obter o resultado do workflow para 266ef6444f8e101063d39534bf4c6d82ccb37564 e aplicar exatamente o diff de clang-format.
2. Remover o passo temporário de preview do lint.yaml.
3. Corrigir a configuração do workflow PPC para construir e executar o alvo ppc_tests dedicado; não confundir 99% da bateria geral com validação PPC completa.
4. Após as mudanças, rodar lint e testes novamente. Não integrar o protótipo ao runtime até o alvo PPC passar.
5. Nenhum APK Android foi produzido.

Local deste registro: repositório marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md na raiz.


## 2026-12-04 — verificação adicional do workflow de diagnóstico

- O commit 266ef6444f8e101063d39534bf4c6d82ccb37564 está presente no branch test/ppc-interior-branch-targets; o arquivo .github/workflows/lint.yaml contém o passo temporário que imprime o diff produzido por clang-format 20.1.8.
- A consulta ao histórico de Actions do repositório não mostrou nenhuma execução associada a esse commit. Portanto, o diff formatado ainda não foi obtido e não se deve afirmar que a formatação foi corrigida.
- A listagem de ferramentas GitHub disponíveis nesta sessão não oferece ação de workflow_dispatch; também não foi feita tentativa de criar PR artificial apenas para disparar CI.
- A bateria geral pós-FILETIME já mostrou que os quatro testes chrono passaram, mas a entrada ppc_tests_NOT_BUILT continua sem execução. O alvo PPC dedicado permanece sem validação.
- Próxima ação segura: usar um evento de PR legítimo para validar o branch, ou aplicar clang-format localmente no ambiente que disponha da versão 20.1.8; depois remover o passo temporário de preview e garantir que o workflow construa explicitamente ppc_tests.

Local deste registro: repositório marcuscastrooutlok-web/Project-VeronicaX, branch android-arm64, arquivo CONTINUATION.md na raiz.


## 2026-12-04 — resultado do CI #30 e correção da configuração PPC

Repositório SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Execuções verificadas no commit de diagnóstico `266ef6444f8e101063d39534bf4c6d82ccb37564`

- Lint & Format Check #30, run `47242737618`: terminou com sucesso, mas a validação de formatação desse run **não é considerada válida para os dois arquivos alterados**, pois o passo temporário executou `clang-format -i` antes do `--dry-run`, modificando a cópia do checkout durante o job.
- O diff real do clang-format 20.1.8 foi obtido no log:
  - `include/rex/chrono/chrono.h`: unir a expressão `since_unix_epoch` em duas linhas conforme o formatter.
  - `include/rex/codegen/ppc/branch_transfer.h`: assinatura `EvaluateBranchTransfer` deve quebrar após `link,` e alinhar os parâmetros seguintes na coluna indicada pelo diff.
- PPC codegen unit tests #20, run `47242737448`: compilação de `unit_tests` passou; 218 testes executáveis passaram (incluindo os quatro testes FILETIME e o teste de modelo semântico PPC). A única falha CTest foi `ppc_tests_NOT_BUILT-b12d07c`, porque o workflow não construía o executável PPC dedicado.

### Alterações realizadas no SDK

Todos os commits abaixo estão no branch `test/ppc-interior-branch-targets`:

1. `include/rex/codegen/ppc/branch_transfer.h` — aplicado o alinhamento exato indicado pelo clang-format 20.1.8. Commit `efb17e5d2c2789aae1486d3e20bbc7441f17c0ab`.
2. `include/rex/chrono/chrono.h` — aplicado o diff exato de formatação. Commit `22bac0f1b4a43ecf049ec5c956f65103b91021bc`.
3. `.github/workflows/lint.yaml` — removido o passo temporário de preview/autoformatação, para que o lint valide os arquivos versionados sem modificá-los antes do `--dry-run`. Commit `99643264153ae69f1fd272be08135bb82b1202f6`.
4. `.github/workflows/ppc-codegen-unit-tests.yml` — etapa de build alterada para compilar os alvos `unit_tests` e `ppc_tests`. Commit `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Estado de execução e bloqueios

- A consulta de Actions para o SHA final `707a79ff94657ac1633a9d36411eee82db5f62d1`, evento `push`, retornou zero execuções até esta atualização. Portanto, as alterações de formatação e a nova compilação do alvo PPC ainda **não foram validadas por CI**.
- O lint #30 não deve ser tratado como aprovação definitiva porque o passo temporário formatava os dois arquivos antes do teste.
- A suíte geral confirmou as correções FILETIME; o alvo PPC dedicado ainda não foi construído/executado.
- Não houve integração do protótipo a `FunctionNode`, writer ou runtime. Nenhum APK Android foi produzido.

### Próxima ação

Verificar se o commit final recebe execução de CI por um evento legítimo do GitHub. Se não receber, usar um PR real de validação do branch (sem merge automático) ou outro mecanismo autorizado para disparar os workflows. Depois, conferir lint sem autoformatação e a execução efetiva de `ppc_tests`; não avançar para integração runtime/Android antes disso.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — CI PPC e lint aprovados

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, commit validado `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Resultados reais do GitHub Actions

- PPC codegen unit tests #24 — run `47247889738`: **success**.
  - Job `Build and run C++ unit tests (Linux x86_64)` terminou com sucesso.
  - Etapa `Build unit_tests and ppc_tests` terminou com sucesso, confirmando que os dois alvos foram compilados.
  - Etapa `Run unit tests` terminou com sucesso.
  - Log CTest: `100% tests passed, 0 tests failed out of 1680`; tempo total 23,43 s.
  - A bateria incluiu os testes PPC dedicados (1680 testes, com nomes `ppc.*`) e não houve marcador `NOT_BUILT`.
- Lint & Format Check #34 — run `47247889783`: **success**.
  - `Check C/C++ formatting`, `Check Vulkan dependency pins` e `Run script tests` concluíram com sucesso.
  - O workflow já não contém o passo temporário de autoformatação/preview; o lint validou os arquivos versionados.

### Conclusão desta etapa

Os bloqueios de formatação e de ausência do alvo PPC no CI foram resolvidos e validados. A correção de representação FILETIME também passou na bateria completa de testes. Isso valida a infraestrutura de teste e o modelo PPC isolado; **não** significa que o protótipo de transferência de branches esteja integrado ao `FunctionNode`, ao writer ou ao runtime.

### Próxima etapa técnica

Inspecionar a implementação atual do protótipo e os pontos de integração de `FunctionNode`/writer para desenhar a menor integração segura de branch transfer, com testes unitários específicos antes de qualquer mudança de runtime. Manter a branch de save states separada. Não iniciar build Android nem declarar APK disponível até haver integração funcional e validação própria.

Nenhum APK Android foi produzido nesta etapa.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — inspeção dos geradores de branches PPC interiores

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Evidências no código

- `src/codegen/builders/control_flow.cpp`: `build_b()` e `build_bctr()` distinguem apenas `InternalLabel`, `Function`, `Import` e `Unknown`. Não existe emissão para destino interno de outra função.
- `src/codegen/builders/context.cpp`: `BuilderContext::emit_conditional_branch()` emite `goto` local ou chamada à função/import; para destino desconhecido emite `REX_FATAL`.
- `FunctionGraph::classifyTarget()` em `src/codegen/function_graph.cpp` só reconhece import, entrada de função e endereço contido na função chamadora. Um endereço interior de outra função cai em `Unknown`.
- `FunctionGraph::tryResolveFunction()` resolve rótulo interno, entrada de função e import. Não resolve endereço interior de outra função.
- `FunctionNode::emitCpp()` gera corpos C++ individuais para cada função. Portanto, um `goto` entre duas funções C++ não é uma solução válida.
- `CodegenWriter` particiona os corpos por arquivo C++, mas isso não cria um mecanismo de continuação PPC por endereço.

### Testes que reproduzem o problema

Em `tests/unit/codegen/codegen_writer_test.cpp` já existem fixtures e testes explícitos:
- branch incondicional para o segundo instruction da função seguinte, atualmente esperado como unresolved;
- branch condicional para o mesmo endereço, atualmente esperado como unresolved;
- modelo isolado `EvaluateBranchTransfer` que cobre PC de destino, fallthrough e atualização de LR.

Esses testes confirmam a reprodução do problema, mas ainda não validam transferência entre corpos de função.

### Decisão técnica

Não alterar `classifyTarget()` para retornar `InternalLabel` nesse caso: isso induziria emissão de `goto loc_...` para um rótulo que pertence a outro corpo C++. O modelo isolado `BranchTransfer` não basta para executar o destino, pois ainda não há consumidor no dispatcher/runtime.

### Próximo passo

Inspecionar o contrato do dispatcher/runtime e as macros de chamada indireta para decidir se a transferência pode ser representada como retorno ao dispatcher com PC explícito, ou se será necessário um novo ponto de entrada/continuação gerado por função. Só depois adicionar o tipo de destino e atualizar os testes de writer para esperar transferência válida, mantendo cobertura para LK, condição não tomada e jump tables.

Nenhuma alteração foi feita no código do SDK nesta etapa. Nenhum workflow novo foi disparado e nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — contrato real do dispatcher para branches PPC interiores

SDK inspecionado diretamente: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Evidências confirmadas no runtime

- `include/rex/system/function_dispatcher.h`: `FunctionDispatcher` mantém `function_table_` indexada pelo endereço guest exato. A API pública `GetFunction(guest_address)` só retorna uma função se aquele endereço estiver registrado.
- `src/system/function_dispatcher.cpp`: `FunctionDispatcher::Execute(thread_state, address)` chama `GetFunction(address)`; se não encontrar correspondência exata, retorna falha. Não há loop de despacho por PC arbitrário nem resolução automática para o bloco que contém o endereço.
- `ResolveIndirectFunction(guest_address)` consulta a mesma tabela global do dispatcher. Se não existir entrada para o endereço exato, retorna `InvalidFunctionTrap`, que emite o erro de função não registrada.
- `resources/templates/codegen/_indirect_call.inja`: `REX_CALL_INDIRECT_FUNC` consulta primeiro a tabela de função do módulo e, em caso de slot nulo/fora da faixa, chama `ResolveIndirectFunction`. Isso também exige registro no endereço exato; não é um dispatcher de PC.
- `resources/templates/codegen/init_cpp.inja` gera `PPCFuncMappings` a partir de `functions`, com um mapeamento por função.
- `resources/templates/codegen/register_cpp.inja` gera `SetFunction(endereço, função)` para cada função registrada. Atualmente, a lista vem das entradas de função conhecidas, não de todos os endereços internos de blocos.
- `FunctionDispatcher::ExecuteTrap` salva e restaura o `PPCContext` inteiro para traps/APCs; esse caminho é explicitamente de preservação de estado, não um mecanismo de continuação normal entre blocos. Não reutilizar ExecuteTrap como solução para branch interno.

### Conclusão de arquitetura

A hipótese de “retornar ao dispatcher com um PC PPC explícito” **não é suportada pelo contrato atual**: `Execute` recebe um endereço e procura uma função registrada exatamente nele; não existe um PC de continuação no laço de execução.

A rota mínima compatível com o runtime existente é gerar **entradas de continuação PPC** para os endereços interiores que podem ser destinos externos:
1. identificar o endereço-alvo e a função/bloco que o contém;
2. gerar uma função host de continuação que inicie a execução exatamente naquele endereço, com o mesmo `PPCContext` e base de memória;
3. registrar o endereço guest interior por `SetFunction`/mapeamento, para que chamadas indiretas e despacho exato o encontrem;
4. garantir que a continuação não reinicialize registradores nem execute prólogo lógico da função original;
5. preservar semântica de branch: transferência sem retorno para branch incondicional; condição/fallthrough e atualização de LR para branch condicional com LK; não converter branch em chamada comum.

Ainda é necessário confirmar se o gerador atual consegue emitir um corpo iniciado num bloco interno sem duplicar/invalidar estado local otimizado. Se os registradores PPC forem mantidos em variáveis C++ locais, uma continuação separada não pode simplesmente começar no meio do corpo original. A integração deve primeiro garantir que o estado de máquina necessário esteja materializado em `PPCContext` na fronteira de continuação, ou usar um mecanismo de blocos com estado explícito compartilhado.

### Próxima implementação segura

- Inspecionar como `FunctionNode::emitCpp()` representa os blocos e variáveis locais, e se o builder consegue emitir um bloco escolhido como entrada.
- Projetar um teste de writer que gere duas entradas host para a mesma função guest: entrada normal e continuação em endereço interior; verificar que ambas usam o mesmo contexto e não executam instruções anteriores ao destino.
- Só depois adicionar registro de entradas interiores nos templates/mapeamentos e testar dispatch real com `FunctionDispatcher::Execute` e `REX_CALL_INDIRECT_FUNC`.
- Não modificar ainda o dispatcher nem reutilizar `ExecuteTrap`. Não iniciar build Android/APK antes dos testes de geração e dispatch passarem.

Nenhuma alteração foi feita no SDK nesta inspeção. Nenhum workflow novo foi disparado. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — análise de estado PPC no FunctionNode::emitCpp

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD inspecionado `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Evidências diretas em `src/codegen/function_graph.cpp`

- `FunctionNode::emitCpp()` emite um único corpo C++ por FunctionNode.
- O corpo começa com `DEFINE_REX_FUNC(...)` e `REX_FUNC_PROLOGUE()`.
- Durante a emissão, um único objeto `RecompilerLocalVariables localVariables` é compartilhado por todos os blocos da função.
- Os builders podem alocar variáveis C++ locais para CTR, XER, CR, GPRs (`r0-r31`), FPRs (`f0-f31`), vetores (`v0-v127`), temporários e effective address.
- Essas variáveis são declaradas no escopo do corpo gerado depois que o builder percorre as instruções.
- Portanto, a saída atual pode manter valores PPC em variáveis locais C++, e não necessariamente em `PPCContext` a cada instrução.
- O prólogo também é emitido apenas no início do corpo da função. Uma continuação independente que reutilizasse o trecho de C++ a partir de um endereço interior não herdaria automaticamente as variáveis locais nem o estado de execução anterior.

### Consequência

Não é seguro criar um segundo `PPCFunc` simplesmente copiando o código emitido a partir do alvo interior. Essa função poderia iniciar com variáveis locais zeradas e perder registradores vivos definidos antes do ponto de transferência. Também não é seguro repetir `REX_FUNC_PROLOGUE()` no meio da execução, pois isso pode aplicar inicialização que pertence apenas à entrada normal.

### Direção técnica refinada

Antes de adicionar entradas interiores ao dispatcher, comparar duas alternativas:
1. **Estado explícito por bloco:** gerar cada bloco como uma unidade que lê/escreve registradores no `PPCContext`; as arestas entre blocos passam por uma fronteira com estado completo materializado. Isso permite registrar blocos como entradas host independentes, mas pode aumentar custo de execução.
2. **Continuação dentro do mesmo corpo:** manter os registradores locais e fazer a transferência para labels dentro do mesmo corpo C++; requer que o codegen consiga reunir os blocos do destino no mesmo corpo/owner. Isso não resolve sozinho saltos entre funções host diferentes.

O primeiro protótipo deve medir/validar a materialização do estado PPC em um ponto de transferência, incluindo GPR, FPR, vetores, CR, LR, CTR, XER e estado especial necessário. Também deve comprovar que o destino não executa instruções anteriores nem prólogo indevido.

### Próximo passo objetivo

Inspecionar `RecompilerLocalVariables`, os acessores de registradores em `BuilderContext` e os macros `REX_FUNC_PROLOGUE` para descobrir exatamente quais registradores podem ser locais e quais opções de configuração forçam acesso via `ctx`. Com isso, escolher um protótipo mínimo de bloco com estado explícito e escrever teste de geração antes de modificar o runtime.

Nenhum código de produção foi alterado nesta etapa. Nenhum workflow novo foi disparado; nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — acessores PPC e possibilidade de forçar estado em PPCContext

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Arquivos e evidências

- `src/codegen/builders/builder_context.h`: `RecompilerLocalVariables` controla separadamente a declaração de locais para CTR, XER, reservation, CR[0..7], GPR[0..31], FPR[0..31] e vetores[0..127]. Também há temporários `temp`, `vTemp`, `env` e `ea`.
- `src/codegen/builders/context.cpp`: os acessores confirmam que GPR/FPR/VMX só viram variáveis locais quando as opções correspondentes estão ativadas. CR, CTR, XER e reservation também dependem de flags explícitas.
- `include/rex/codegen/config.h`: todas essas flags têm valor padrão `false`:
  - `nonArgumentRegistersAsLocalVariables`
  - `nonVolatileRegistersAsLocalVariables`
  - `crRegistersAsLocalVariables`
  - `ctrAsLocalVariable`
  - `xerAsLocalVariable`
  - `reservedRegisterAsLocalVariable`
- `localizeNonVolatiles()` ainda exige `!fn.sharesRegisters()`; portanto funções configuradas para compartilhar registradores não localizam não-voláteis por esse caminho.
- Com as flags acima desligadas, os acessores de registradores guest retornam expressões `ctx.rN`, `ctx.fN`, `ctx.vN`, `ctx.crN`, `ctx.ctr`, `ctx.xer` e `ctx.reserved`. Os temporários `temp`, `vTemp`, `env` e `ea` continuam locais, mas não são o armazenamento arquitetural dos registradores PPC.
- `include/rex/ppc/context.h` confirma que `PPCContext` contém GPR, FPR, VMX, LR, CTR, XER, reservation, CR, FPSCR e VSCR saturation state.
- `include/rex/ppc/func.h` define a assinatura padrão de função guest como `void(PPCContext& ctx, uint8_t* base)`.

### Consequência técnica

Existe uma rota de protótipo de baixo impacto: gerar uma configuração de codegen com todas as flags de localização de registradores guest desligadas para funções/blocos que possam ser destinos de continuação. Assim, os valores arquiteturais passam a residir em `PPCContext`, permitindo que uma função de continuação separada leia o estado que a função de origem deixou no contexto.

Isso **ainda não prova** que a continuação seja segura: é necessário verificar o efeito exato de `REX_FUNC_PROLOGUE()`, a inicialização/atualização de FPSCR e qualquer estado auxiliar mantido fora de PPCContext. Também será necessário garantir que a geração da continuação não emita prólogo de entrada normal nem instruções anteriores ao endereço-alvo.

### Próximo passo

1. Localizar a definição efetiva de `REX_FUNC_PROLOGUE` no código/template que fornece o macro e documentar seus efeitos.
2. Verificar como `emitCpp()` declara os temporários e como a configuração chega a `BuilderContext`.
3. Criar teste de geração com as flags locais desligadas, comprovando que os registradores usados no bloco são referenciados por `ctx`.
4. Criar protótipo de continuação sem prólogo normal e testar estado PPC entre duas funções geradas antes de alterar dispatcher/mapeamentos.

Nenhuma alteração de produção foi feita no SDK nesta etapa. Nenhum workflow novo foi disparado; nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — definição de REX_FUNC_PROLOGUE e escopo do estado

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Resultado da inspeção

Arquivo: `resources/templates/codegen/pch_h.inja`.

- `REX_FUNC_PROLOGUE()` não inicializa registradores PPC, não limpa `PPCContext` e não reinicia o estado guest.
- Em Clang, o macro aplica `__builtin_assume(((size_t)base & 0x1F) == 0)`; em GCC, verifica/alimenta ao compilador a mesma premissa de alinhamento de 32 bytes. Com profiling, também abre uma zona Tracy.
- Portanto, o prólogo em si não é o bloqueio de estado para uma continuação. Ainda assim, a continuação deve manter o contrato de alinhamento de `base`; profiling também pode gerar uma zona separada.
- `FunctionNode::emitCpp()` declara os registradores PPC localizados com inicialização vazia/zero (`PPCRegister rN{}`, etc.). Isso reforça que qualquer continuação separada deve ser emitida com as flags de localização desativadas, ou terá locais novos sem os valores vivos da função de origem.
- Os acessores de registradores em `src/codegen/builders/context.cpp` usam `ctx.rN`, `ctx.fN`, `ctx.vN`, `ctx.crN`, `ctx.ctr`, `ctx.xer` e `ctx.reserved` quando as flags respectivas estão desligadas.
- `PPCContext` inclui GPR, FPR, VMX, LR, CTR, XER, reservation, CR, FPSCR e VSCR saturation state. A geração de operações FPSCR escreve em `ctx.fpscr`; operações vetoriais ainda precisam ser verificadas para confirmar atualização de `ctx.vscr_sat`.

### Conclusão

O prólogo não impede uma continuação separada. O principal requisito de estado permanece: impedir variáveis locais para todos os registradores arquiteturais e garantir que os blocos gerados usem diretamente o mesmo `PPCContext`. Não se deve, contudo, gerar uma continuação copiando apenas parte do texto C++ atual: é necessário um caminho explícito de emissão por endereço/bloco, sem emitir instruções anteriores ao destino.

### Próximo passo de implementação

Criar primeiro um teste de codegen que:
1. construa uma função com pelo menos dois blocos e valores PPC definidos antes do ponto de continuação;
2. gere a entrada normal e uma entrada alternativa no segundo bloco;
3. verifique que o código da continuação acessa registradores por `ctx`, não declara/usa cópias locais zeradas;
4. verifique que o corpo alternativo começa no endereço-alvo, sem instruções anteriores;
5. valide que `base` continua sendo o mesmo ponteiro alinhado e que FPSCR/VSCR permanecem no contexto.

Antes de implementar o teste, inspecionar a estrutura das fixtures de `tests/unit/codegen/codegen_writer_test.cpp` para reutilizar o harness existente. Nenhum código de produção foi alterado; nenhum workflow foi disparado; nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — fixture de codegen e plano de teste para entradas de continuação PPC

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Fixture existente confirmado

Arquivo: `tests/unit/codegen/codegen_writer_test.cpp`.

- O arquivo já inclui `rex/codegen/test_support.h`, `CodegenContext`, `CodegenWriter` e um `TestModule` com binário PPC sintético.
- `InteriorBranchFixture` cria um módulo de três instruções em big-endian: uma instrução de branch na função de origem, um `blr` na entrada da função-alvo e outro `blr` no endereço interior.
- O fixture registra duas funções distintas no grafo: origem em `0x82000000` com 4 bytes e alvo em `0x82000004` com 8 bytes. O destino do branch é `0x82000008`, isto é, a segunda instrução da função-alvo.
- Os testes existentes executam `CodegenWriter::write(true)` e confirmam que tanto `b` quanto `bc` para esse endereço são emitidos como unresolved. O teste do modelo isolado também cobre fallthrough, transferência e atualização de LR.
- O harness já é suficiente para reproduzir a falha no nível do writer; não é necessário criar outro módulo fake ou outra infraestrutura de teste.

### O que a fixture ainda não prova

- Não testa duas entradas host para uma mesma função guest.
- Não testa emissão começando em um bloco/endereço interior.
- Não verifica se registradores definidos antes do destino são preservados no mesmo `PPCContext`.
- Não executa o dispatcher/runtime nem comprova que o endereço interior foi registrado na tabela de funções.
- Portanto, substituir apenas a expectativa de unresolved por uma expectativa de sucesso seria prematuro.

### Plano de teste incremental aprovado pela inspeção

1. Manter os dois testes atuais como regressão enquanto o novo caminho não estiver implementado.
2. Adicionar teste de emissão de continuação usando o mesmo `TestModule`/fixture, com instruções sintéticas que leiam e escrevam registradores guest antes e depois do endereço-alvo.
3. Gerar a entrada normal e a continuação a partir do endereço interior; verificar que a continuação não contém instruções anteriores ao alvo.
4. Na configuração de continuação, manter desligadas todas as opções de localização de registradores guest: `nonArgumentRegistersAsLocalVariables`, `nonVolatileRegistersAsLocalVariables`, `crRegistersAsLocalVariables`, `ctrAsLocalVariable`, `xerAsLocalVariable` e `reservedRegisterAsLocalVariable`. As referências arquiteturais esperadas devem ser feitas por `ctx`; temporários `temp`, `vTemp`, `env` e `ea` podem continuar locais.
5. Incluir cobertura para GPR, FPR, VMX, CR, LR, CTR, XER, reservation e estado especial FPSCR/VSCR. Verificar especificamente se cada builder relevante grava o estado especial no contexto antes de permitir a troca de entrada.
6. Só depois do teste de geração passar, adicionar teste de registro/execução no dispatcher: o endereço guest interior deve mapear para a função host de continuação e executar com o mesmo `PPCContext` e `base` alinhado.
7. Preservar casos de branch condicional não tomado, branch tomado, LK=0 e LK=1; depois estender para jump tables/indirect branches.

### Decisão desta etapa

A próxima alteração de código deve ser um teste de geração focado em entrada alternativa e estado context-backed, não uma mudança em `classifyTarget()` nem um patch direto no dispatcher. O harness existente é adequado para a parte de writer; o teste de dispatcher deve usar a infraestrutura runtime própria, sem simular a tabela com mocks que não reproduzam `FunctionDispatcher::Execute`.

Nenhum arquivo do SDK foi alterado nesta etapa. Nenhum workflow foi disparado e nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — limite real do harness de writer e ponto correto do próximo teste

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD de referência `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Inspeção direta

Arquivos:
- `tests/unit/codegen/codegen_writer_test.cpp`
- `src/codegen/function_graph.cpp`
- `src/codegen/builders/builder_context.h`
- `src/codegen/builders/context.cpp`
- `include/rex/codegen/config.h`

Confirmações:
- `InteriorBranchFixture` já cria um módulo PPC sintético com três instruções e duas funções: brancher em `0x82000000` (4 bytes) e alvo em `0x82000004` (8 bytes). O branch aponta a `0x82000008`, segunda instrução da função-alvo.
- Os testes de writer existentes cobrem `b` (`0x48000008`) e `beq` (`0x40820008`) e confirmam a saída unresolved. Devem permanecer como testes de regressão até haver implementação real.
- `FunctionNode::emitCpp(const EmitContext&) const` não recebe endereço inicial/bloco selecionado. Ele percorre todos os blocos da função, cria um único corpo C++, coleta labels, mantém um único `RecompilerLocalVariables` e declara os locais no final.
- A emissão de cada função é independente. O writer não fornece API para gerar uma segunda entrada host no meio de um `FunctionNode` existente.
- `BuilderContext` já permite acesso por contexto para GPR/FPR/VMX/CR/CTR/XER/reservation quando as flags de localização estão desligadas. Isso pode ser aproveitado no caminho de emissão alternativo, mas não cria esse caminho por si só.
- As opções relevantes em `RecompilerConfig` são: `nonArgumentRegistersAsLocalVariables`, `nonVolatileRegistersAsLocalVariables`, `crRegistersAsLocalVariables`, `ctrAsLocalVariable`, `xerAsLocalVariable` e `reservedRegisterAsLocalVariable`.

### Consequência para a implementação

Não é correto apenas alterar as expectativas dos testes de writer nem classificar o destino interior como label interno: o destino está em outro corpo C++ e não há uma API atual de emissão por endereço inicial.

A menor extensão arquitetural a prototipar é uma rotina de emissão de bloco/continuação que receba explicitamente o endereço inicial e um modo de estado context-backed. Deve compartilhar a lógica de decode/builders de `emitCpp`, mas começar no bloco/endereço solicitado e não criar cópias locais dos registradores guest. Depois, o writer pode emitir e registrar essa entrada alternativa. Evitar duplicar manualmente todo o método sem extrair a lógica comum.

### Ordem de testes ajustada

1. Extrair ou encapsular a emissão de instruções por intervalo/bloco, preservando o caminho normal sem alteração de saída.
2. Adicionar teste unitário de emissão que compare a saída normal com a continuação iniciada em `0x82000008`, comprovando ausência das instruções de `0x82000004) e referências `ctx.*` para estado guest.
3. Cobrir registradores especiais e CSR/VSCR nos builders que efetivamente os modificam; não presumir que a simples configuração cobre estado auxiliar.
4. Adicionar representação da entrada de continuação ao writer e aos arquivos de registro/mapeamento.
5. Testar o endereço exato por `FunctionDispatcher::Execute` e chamada indireta.
6. Só então converter os testes de unresolved em testes de transferência funcional e ampliar a cobertura de semântica PPC.

### Estado desta etapa

Nenhum código do SDK foi alterado. Nenhum workflow foi disparado; nenhum APK foi produzido. Os testes unresolved permanecem intactos. A branch `save-state-frame-prototype` não foi acessada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — verificação da configuração dos builders e limite da extração

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD de referência `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Arquivos confirmados

- `src/codegen/builders/builder_context.h`: `BuilderContext` recebe `const EmitContext&`; sua configuração é obtida por `emitCtx.config`.
- `src/codegen/builders/context.cpp`: os acessores de GPR/FPR/VMX/CR/CTR/XER/reservation escolhem entre variável local e `ctx` usando diretamente os flags de `RecompilerConfig`.
- `include/rex/codegen/config.h`: os seis flags de localização são campos mutáveis da configuração, mas a referência entregue ao builder é const.
- `include/rex/codegen/function_node.h`: a API pública atual é somente `emitCpp(const EmitContext&)`; não há parâmetro para endereço inicial, faixa, modo context-backed ou contexto alternativo.
- `src/codegen/function_graph.cpp`: o método ainda combina coleta de labels/hooks, detecção tardia de jump tables, despacho dos builders, SEH e declaração final dos locais em um único fluxo.

### Consequência

Desligar os flags em uma cópia isolada da configuração não pode ser feito localmente pelo builder atual, pois ele recebe o `EmitContext` por referência const. O modo de continuação precisa ser introduzido explicitamente na API de emissão (ou em um contexto de emissão derivado), sem mutar a configuração global compartilhada.

Também não é seguro extrair somente o laço de instruções sem decidir como transportar o estado associado: labels/emittedLabels, `activeJt`, `lateJumpTables`, `CSRState`, `allRecompiled`, hooks, SEH e `RecompilerLocalVariables`. A extração deve preservar todos esses elementos e a ordem exata de processamento.

### Decisão técnica desta etapa

Não foi feita uma edição parcial de `function_graph.cpp`: o método é acoplado demais para uma substituição textual segura, e uma extração incompleta poderia alterar o codegen normal. O próximo patch deve primeiro introduzir um pequeno objeto/estrutura de opções de emissão que permita selecionar início/fim e forçar estado arquitetural em `PPCContext`, depois refatorar o laço para receber esse estado compartilhado. O comportamento padrão de `emitCpp(ctx)` deve permanecer byte-a-byte equivalente nos testes existentes.

Nenhum arquivo do SDK foi alterado. Nenhum workflow foi disparado; nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — inspeção integral do fluxo de emissão PPC para continuação

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Confirmação adicional no código

- `FunctionNode::emitCpp(const EmitContext&) const` faz a coleta de labels/hooks numa primeira passagem sobre todos os blocos e, numa segunda passagem, percorre todos os blocos para decodificar e despachar instruções.
- O fluxo de emissão mantém estado único entre instruções: `activeJt`, `allRecompiled`, `CSRState`, `RecompilerLocalVariables`, `lateJumpTables` e `emittedLabels`.
- A detecção tardia de jump tables usa instruções anteriores ao endereço atual (`data - i)); uma emissão iniciada no meio de um bloco precisa preservar contexto suficiente para essa detecção ou desativá-la de modo explícito e seguro.
- Hooks são coletados na primeira passagem e executados antes/depois das instruções conforme `afterInstruction`. SEH e chamadas auxiliares são emitidos no fechamento do corpo.
- `BuilderContext` recebe `const EmitContext&` e não tem hoje uma opção local de emissão para forçar registradores em `PPCContext`.
- As declarações finais de registradores locais usam inicialização vazia, por exemplo `PPCRegister rN{};`, portanto não transportam valores vivos de outra entrada host.

### Decisão de implementação

Não aplicar um patch textual parcial ao laço atual. O primeiro patch de produção deverá criar uma API explícita de opções de emissão (intervalo/endereço inicial e modo context-backed) e passar esse modo aos builders sem alterar `RecompilerConfig` global. A extração/refatoração precisa manter a ordem de coleta de labels, hooks, jump tables, CSR, SEH e declaração de temporários. A chamada padrão `emitCpp(ctx)` deverá preservar a saída existente.

### Estado verificável

- Nenhum arquivo de produção do SDK foi alterado nesta etapa.
- Os testes existentes de branch interior continuam marcando os casos `b` e `bc` como unresolved; não foram enfraquecidos.
- Nenhum workflow novo foi disparado e nenhum APK foi produzido.
- A branch `save-state-frame-prototype` não foi acessada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — confirmação dos pontos de entrada dos builders e da emissão

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD de referência `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Arquivos inspecionados nesta etapa

- `include/rex/codegen/function_node.h`
- `include/rex/codegen/codegen_context.h`
- `include/rex/codegen/function_graph.h`
- `include/rex/codegen/code_emitter.h`
- `src/codegen/function_graph.cpp`
- `src/codegen/builders/builder_context.h`
- `src/codegen/builders/context.cpp`
- `src/codegen/codegen_writer.cpp`
- `tests/unit/codegen/codegen_writer_test.cpp`

### Constatações adicionais

- A API pública de emissão continua sendo apenas `FunctionNode::emitCpp(const EmitContext&)`; não existe overload para intervalo, endereço inicial ou modo de continuação.
- `CodegenWriter` monta a lista de funções a partir dos nós do `FunctionGraph` e emite uma definição por nó. Não há no writer um registro de entradas alternativas pertencentes a uma função existente.
- Os acessores dos builders consultam diretamente os seis flags de localização em `emitCtx.config`; não existe atualmente um override por chamada de emissão.
- `BuilderContext` usa também o estado de localização para sincronização de registradores ao chamar SEH funclets. O modo context-backed precisa evitar tanto a criação de locais quanto os caminhos de sincronização que presumem locais ativos.
- `FunctionNode::emitCpp` tem dois passes: coleta labels/declarações de hooks e emissão de instruções. O segundo passe mantém estado de jump table, CSR, labels já emitidos, status de recompilação e variáveis locais.
- O harness `InteriorBranchFixture` cobre o writer e confirma os casos unresolved, mas não é ainda um teste de emissão alternativa; não alterar essas expectativas antes da implementação.

### Limite para o próximo patch

A estrutura `EmitContext` usada pelo método não está declarada nos headers inicialmente esperados; ela precisa ser localizada na árvore exata da branch antes de alterar assinaturas. Não introduzir uma estrutura de opções presumindo seus membros ou dependências. O patch deve primeiro localizar a definição real de `EmitContext`, então adicionar opções explícitas sem mudar a semântica da emissão padrão. Em seguida, fazer os builders consumirem o modo context-backed e criar teste de saída gerada.

### Resultado desta etapa

Nenhum arquivo de produção do SDK foi alterado e nenhum workflow foi iniciado. O HEAD do SDK permanece `707a79ff94657ac1633a9d36411eee82db5f62d1`; os testes de branches interiores continuam intactos. Nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-04 — localização exata de EmitContext

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD de referência `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Descoberta corrigindo a busca anterior

A definição real de `EmitContext` está em `include/rex/codegen/function_types.h`, não em um header separado nem em `codegen_context.h`. O arquivo define o contexto com referências const para `BinaryView`, `RecompilerConfig` e `FunctionGraph`, mais `entryPoint`, `resolver` e ponteiro opcional `referenced`. Portanto, a declaração foi localizada e inspecionada diretamente na branch ativa; a observação anterior de que a definição ainda não tinha sido encontrada fica superada.

Arquivos verificados nesta etapa:
- `include/rex/codegen/function_types.h` — definição completa de `EmitContext` (blob `8c6772dff13f17420a3ff93e6cd2d1230d52c0dd`).
- `include/rex/codegen/function_node.h` — assinatura `emitCpp(const EmitContext&) const` (blob `569acf295fb6ea316552c95c49ff736551514f9c`).
- `src/codegen/codegen_writer.cpp` — construção agregada atual do contexto e chamada `fn->emitCpp(emitCtx)` (blob `a0484fb45e39a0ee0644db75c185b80a71338b87`).
- `include/rex/codegen/config.h` — flags de localização pertencem a `RecompilerConfig` (blob `8200139a62d727f28389cfd0566d5fccfb57d8df`).

### Próxima implementação segura

As opções de emissão podem ser acrescentadas ao próprio `EmitContext` como campo opcional com valor padrão, preservando os inicializadores existentes (o writer atual usa inicialização agregada posicional). Antes de editar, conferir todos os inicializadores agregados de `EmitContext` e os consumidores em `BuilderContext`; adicionar campos somente ao final evita deslocar os argumentos existentes. O modo context-backed precisa ser explícito e aplicado aos acessores de registradores e aos caminhos SEH, sem alterar `RecompilerConfig` global. Ainda não foi feita alteração de produção: primeiro mapear todos os pontos de construção/consumo e projetar teste que demonstre a diferença na saída gerada.

Nenhum workflow novo foi iniciado e nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-05 — mapa de construção e consumo de EmitContext concluído

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD de referência `707a79ff94657ac1633a9d36411eee82db5f62d1`.

### Pontos confirmados no código

- Definição: `include/rex/codegen/function_types.h`. `EmitContext` é agregado e seus campos atuais são `binary`, `config`, `graph`, `entryPoint`, `resolver` e `referenced`.
- Construção no pipeline de produção: `src/codegen/codegen_writer.cpp`, uma instância agregada por execução de `write()`; o writer define `resolver` e `referenced` e passa o contexto a cada `fn->emitCpp(emitCtx)`.
- API pública de emissão: `include/rex/codegen/function_node.h`; apenas `emitCpp(const EmitContext&) const`.
- Consumo por instrução: `src/codegen/function_graph.cpp` cria um `BuilderContext` por instrução, passando o mesmo `EmitContext`, estado local de registradores, CSR e jump table ativa.
- Estrutura do builder: `src/codegen/builders/builder_context.h`; o builder mantém referência const a `EmitContext`.
- Acessores: `src/codegen/builders/context.cpp`. Os seis flags de localização são consultados diretamente em `config()`: GPR/FPR/VMX usam `nonArgumentRegistersAsLocalVariables` e `nonVolatileRegistersAsLocalVariables`; CR usa `crRegistersAsLocalVariables`; CTR, XER e reservation usam seus flags próprios. Os temporários `temp`, `vTemp`, `env` e `ea` continuam locais independentemente desses flags.

### Consequência para o patch

O único ponto de construção de `EmitContext` encontrado no pipeline é o writer; buscas adicionais por padrões de inicialização e a inspeção dos arquivos consumidores não mostraram outros construtores de produção. Adicionar um campo de opções ao final do agregado mantém a posição dos seis campos atuais, mas ainda exige verificar inicializadores nos testes e demais targets antes da mudança. Para o modo context-backed, os acessores precisam ignorar os flags de localização sem alterar `RecompilerConfig`; os temporários não arquiteturais continuam sendo declarados normalmente. O tratamento SEH permanece uma condição separada: a emissão de funclets e a sincronização do chamador precisam ser avaliadas para o modo alternativo antes de habilitá-lo com SEH.

### Situação

Nenhum código de produção foi modificado nesta etapa; nenhum workflow foi disparado e nenhum APK foi produzido. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-07 — modo context-backed de registradores PPC e validação inicial

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Alteração de produção registrada

- Commit `67ed9549278e403d9ed3deee03119a8cbe5e6e86`: adicionou `EmitContext::contextBackedRegisters`, com padrão `false`, e fez os acessores de GPR, FPR, VMX, CR, CTR, XER e reservation em `src/codegen/builders/context.cpp` ignorarem a localização em variáveis locais quando a opção está ativa.
- Commit `aa5bd2a4198419396071fdea9d3aadce41c6e7ed`: ajuste de formatação no mesmo arquivo.
- Commit `76f44e5941cd602bdf32f3323c71200e3b78b274`: último ajuste de clang-format no accessor VMX.
- Os temporários `temp`, `vTemp`, `env` e `ea` continuam locais. A opção permanece desligada por padrão; a emissão normal não foi globalmente alterada.

### CI confirmada no commit 76f44e

- Lint & Format Check #38 — run `47731827383`: sucesso.
- PPC codegen unit tests #28 — run `47731827356`: sucesso.
- A CI confirma compilação/testes e formatação do estado atual. Ainda não existe teste unitário dedicado que exercite `contextBackedRegisters=true`; portanto, não declarar essa semântica especificamente coberta.
- Esses workflows não integram a transferência de branches interiores, não registram endereços alternativos no dispatcher e não produzem APK.

### Auditoria de SEH — risco identificado

- `FunctionNode::emitCpp` em `src/codegen/function_graph.cpp` mantém fluxo especial de SEH, incluindo fechamento/captura, chamadas de handlers `__finally` e helper de restauração de registradores.
- O grafo marca determinados funclets com `sharesRegisters()`; os caminhos de sincronização entre função e funclet pressupõem estado de registradores compartilhado.
- Os acessores context-backed mudam a representação dos registradores arquiteturais para `ctx.*`, mas isso por si só não valida a interação com funclets, handlers, restauração de registradores ou estado auxiliar.
- Decisão: não habilitar o modo context-backed em funções com SEH até auditar e testar esses caminhos. A opção continua opt-in e false por padrão.

### Próxima etapa concreta

1. Localizar o header exato que define `ppc_insn` e os includes usados pelos builders, para adicionar um teste direto dos acessores reais.
2. Testar os dois modos com flags de localização ativados: modo legado deve produzir nomes/flags locais; modo context-backed deve produzir referências `ctx.*` e não marcar registradores arquiteturais como locais. Confirmar também que temporários não arquiteturais continuam locais.
3. Rodar CI e registrar os resultados; depois auditar SEH/funclets e estado auxiliar (incluindo FPSCR/VSCR) antes de qualquer ativação na emissão de continuação.
4. Só então prosseguir para API de emissão por endereço interior, registro de entradas alternativas e testes no dispatcher.

### Estado e limites

- HEAD confirmado do SDK nesta etapa: `76f44e5941cd602bdf32f3323c71200e3b78b274`.
- Os testes existentes de branch interior `b` e `bc` continuam como regressão e não tiveram suas expectativas alteradas.
- Não há ainda teste dedicado do novo flag, suporte funcional completo a branches interiores ou APK gerado.
- A branch `save-state-frame-prototype` não foi modificada nem usada.
- Não houve alteração no código do repositório Project-VeronicaX nesta etapa; este registro atualiza apenas a continuidade.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-07 — testes diretos de registradores context-backed adicionados

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Alterações gravadas

- Commit `c96f1b6ca86053afec8362be74a892fd33daf271`:
  - Incluiu `src/codegen/builders/builder_context.h` e `<ppc.h>` no teste `tests/unit/codegen/codegen_writer_test.cpp`.
  - Adicionou teste com os flags de localização ativados, cobrindo modo legado e modo `contextBackedRegisters=true`.
  - No modo legado, verifica nomes locais e marcação dos flags locais para GPR/FPR/VMX/CR/CTR/XER/reservation.
  - No modo context-backed, verifica referências `ctx.*`, ausência de marcação de registradores arquiteturais como locais e permanência dos temporários `temp`, `vTemp`, `env` e `ea` como locais.
  - Os testes existentes de branches interiores permanecem inalterados.
- Commit `e8c4140242f13716c9e8e261e5e38e1824f8fab8`:
  - Adicionou `disasm` como dependência direta de `unit_tests` em `tests/unit/CMakeLists.txt`, pois o diretório de `ppc.h` é include privado de `rexcodegen` e é publicado pelo target `disasm`.

### CI disparada — ainda pendente nesta atualização

- PPC codegen unit tests #30 — run `47940149720`, commit `e8c4140242f13716c9e8e261e5e38e1824f8fab8`: estava `in_progress` na última consulta.
- Lint & Format Check #40 — run `47940149519`, mesmo commit: estava `in_progress`.
- Lint & Format Check #39 — run `47940141976`, commit `c96f1b6ca86053afec8362be74a892fd33daf271`: estava `in_progress`.
- PPC codegen unit tests #29 — run `47940141918`, commit `c96f1b6ca86053afec8362be74a892fd33daf271`: estava `in_progress`.
- Não registrar sucesso até consultar as conclusões finais. Caso algum workflow falhe, inspecionar o log e corrigir antes de prosseguir.

### Limites mantidos

- O teste cobre a escolha de expressão e a marcação dos registradores locais; não prova ainda a execução de uma continuação PPC real.
- Não há ainda emissão de entrada alternativa por endereço interior, mapeamento de endereço interior no dispatcher, integração completa de branches ou APK.
- A auditoria de SEH/funclets e estado auxiliar (FPSCR/VSCR) continua obrigatória antes de habilitar context-backed em funções reais de continuação.
- A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-07 — Recuo do teste inválido de BuilderContext

- SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.
- CI dos commits de teste anteriores falhou por dois motivos concretos: clang-format na linha 384 de `tests/unit/codegen/codegen_writer_test.cpp`; compilação falhou na linha 402 porque `ppc_insn` é um tipo incompleto nesse contexto de teste.
- Removido o teste que tentava instanciar diretamente `ppc_insn` (commit `02276cea2439f7762ec21c22b61b2a7db1898d9e`).
- Removida a dependência direta `disasm` adicionada apenas para esse teste (commit `86f4fb1898022c9655ec62b6dc1d495ad2737385`).
- O código de produção que introduz `EmitContext::contextBackedRegisters` permanece; a cobertura unitária específica desse modo ainda não foi estabelecida. Não declarar essa funcionalidade validada apenas com os testes anteriores.
- A próxima validação deve aguardar os workflows disparados pelos commits corretivos e, depois, desenhar um teste sem exigir instância de `ppc_insn` incompleto. Não ativar context-backed para SEH/funclets antes da auditoria.
- Nenhuma alteração na branch `save-state-frame-prototype`.
- Nenhum APK foi produzido nesta etapa.


## 2026-12-07 — Correção adicional dos testes PPC após CI

Repositório SDK: `marcuscastrooutlok-web/rexglue-sdk`  
Branch: `test/ppc-interior-branch-targets`

Após os commits corretivos `02276ce` e `86f4fb1`, foram consultados os workflows do commit `86f4fb1`:

- PPC codegen unit tests #32, run `47948444081`: falhou na compilação porque `tests/unit/codegen/codegen_writer_test.cpp:29` ainda incluía `<ppc.h>`, cabeçalho não encontrado nesse alvo (`fatal error: 'ppc.h' file not found`).
- Lint & Format Check #42, run `47948444054`: falhou por formatação em `tests/unit/codegen/codegen_writer_test.cpp:384`.

Correção aplicada:
- Commit `48ef70f2c6283630c71bf90d14338415bba14059`: removidos os includes residuais de `codegen/builders/builder_context.h` e `<ppc.h>` do teste, pois o teste que os utilizava foi removido.
- A consulta imediata aos workflows associados ao commit `48ef70f2` ainda não retornou execuções. Portanto, a validação CI desse commit está pendente e não deve ser descrita como aprovada.

Estado técnico permanece: `contextBackedRegisters` existe no código de produção, mas ainda não tem teste dedicado aprovado. Não há suporte completo de transferência para branches interiores, nem APK produzido. Não ativar o modo para SEH/funclets antes da auditoria. Branch `save-state-frame-prototype` permanece intocada.


## 2026-12-08 — Resultado dos workflows PPC #33/#43

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

Commit validado: `48ef70f2c6283630c71bf90d14338415bba14059`.

- PPC codegen unit tests #33, run `47951959006`: **success**. A remoção dos includes residuais resolveu o erro de compilação que impedia o alvo de testes.
- Lint & Format Check #43, run `47951959058`: **failure**, apontando formatação em `tests/unit/codegen/codegen_writer_test.cpp:380` (fechamento final do arquivo).

Correção subsequente:
- Commit `33f239d2b0ee14b2cc9f987e9879e55b0b4d2868`: normalizado o final do arquivo para uma única quebra de linha. Workflows desse commit ainda precisam ser consultados; não presumir aprovação.

O teste específico de `contextBackedRegisters` continua pendente. O CI #33 valida a compilação e os testes existentes, não o comportamento novo dessa opção. Nenhum APK foi produzido; branches interiores ainda não estão integradas de ponta a ponta. Não ativar o modo para SEH/funclets sem auditoria. Branch `save-state-frame-prototype` não foi modificada.



## 2026-12-08 — CI confirmada após correção de formatação

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

Commit avaliado: `33f239d2b0ee14b2cc9f987e9879e55b0b4d2868`.

- Lint & Format Check #44, run `47955397500`: **success**.
- PPC codegen unit tests #34, run `47955397534`: **success**.
- A correção no final de `tests/unit/codegen/codegen_writer_test.cpp` eliminou a falha de formatação.
- Esses resultados confirmam lint, compilação e testes unitários existentes no commit; não confirmam ainda o comportamento de `EmitContext::contextBackedRegisters=true`, pois o teste direto anterior foi removido devido ao tipo incompleto `ppc_insn`.

### Próximo passo técnico

Evitar reinstanciar `BuilderContext` no teste. Extrair a decisão de localização para uma função/helper pequeno e testável que receba o tipo de registrador, índice, flags de configuração e `contextBackedRegisters`; fazer os acessores reais usarem esse helper e testar a matriz legado/context-backed sem depender de `ppc_insn`. O teste deve comprovar que context-backed prevalece sobre os flags de localização para registradores arquiteturais, enquanto temporários continuam locais. Manter o modo desabilitado por padrão e não habilitá-lo em SEH/funclets até auditoria específica.

Estado: nenhum APK; nenhuma integração completa de branch interior no dispatcher. A branch `save-state-frame-prototype` permanece intocada.


## 2026-12-10 — teste real de emissão GPR context-backed e CI aprovada

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Alteração validada

- Commit `69da7c2dbfcfab72243b27e17cd4b908444be609` (`test(codegen): assert context-backed GPR emission`).
- O fixture `WriterFixture` passou a aceitar a configuração `contextBackedRegisters` e uma instrução PPC de teste.
- O teste `Context-backed codegen emits architectural GPR accesses through PPCContext` injeta a instrução `addi r11, r0, 0x1234`, executa `CodegenWriter::write(false)` e inspeciona os arquivos C++ gerados.
- As asserções confirmam que a saída contém `ctx.r11` e não contém a atribuição local `r11 =`.
- A configuração do fixture mantém `nonArgumentRegistersAsLocalVariables = true`, tornando o teste capaz de verificar que o modo context-backed prevalece sobre a localização local para esse acesso GPR.
- O teste não instancia diretamente o tipo incompleto `ppc_insn`; portanto, evita a causa da falha anterior.

### CI confirmada no commit 69da7c2

Consulta aos workflows associados ao commit completo:

- PPC codegen unit tests #56 — run `48637288889`: **success**.
- Lint & Format Check #66 — run `48637288863`: **success**.

Esses resultados validam a compilação/execução do teste de emissão GPR e a formatação do commit. A cobertura ainda é específica para GPR `r11`; não comprova automaticamente FPR, VMX, CR, CTR, XER, reservation, FPSCR/VSCR, SEH ou funclets.

### Próximos passos obrigatórios

1. Ampliar os testes de saída gerada para FPR, VMX, CR, CTR, XER e reservation, sem instanciar tipos incompletos no harness.
2. Auditar separadamente FPSCR/VSCR, SEH, funclets, handlers e sincronização/restauração de registradores.
3. Só depois de cobertura suficiente, avaliar a ativação do modo context-backed nos caminhos de continuação.
4. Retomar a implementação de entradas alternativas e transferência de execução para branches interiores; a aprovação deste teste não implementa dispatcher nem resolve, por si só, os 11 destinos interiores anteriormente registrados.
5. Integrar as alterações validadas ao Project-VeronicaX e executar a geração/build Android ARM64.
6. Não declarar APK funcional até existir artefato verificável e teste real no aparelho.

### Estado e isolamento

- SDK: commit validado `69da7c2dbfcfab72243b27e17cd4b908444be609`, branch `test/ppc-interior-branch-targets`.
- Project-VeronicaX: esta atualização documental foi registrada na branch `android-arm64`; não implica alteração de código do projeto nesta etapa.
- Não há APK funcional confirmado.
- A branch `save-state-frame-prototype` não foi alterada nem acessada nesta etapa.
- As aprovações #56/#66 não devem ser interpretadas como conclusão do suporte a branches interiores ou da recompilação Android.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-10 — isolamento e testes da política context-backed por classe de registrador

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Alterações enviadas

- `583ce91b7fb2042d2c3395cf6233da3b51e82b96`: adiciona helpers constexpr puros para as regras de localização de GPR, FPR e VMX. A lógica de classe foi isolada para permitir teste sem instanciar `ppc_insn`, que permanece incompleto no alvo de testes.
- `07a5a10b48ce5ad09231e5112f3d507f5f39a6c2`: faz os acessores reais `r()`, `f()` e `v()` usarem os helpers testáveis. As regras de registradores não voláteis continuam respeitando `sharesRegisters()`.
- `098b2b0b3fb7b2bd5ddc9ac99159a5a24934b8e5`: acrescenta testes de limites e precedência para GPR, FPR e VMX128, incluindo faixas estendidas e o override context-backed. Também mantém a verificação comum usada por CR, CTR, XER e reservation.
- O teste de saída gerada do commit anterior `69da7c2` continua verificando um caso GPR real (`addi r11` produz `ctx.r11`).

### CI do novo commit

Commit avaliado: `098b2b0b3fb7b2bd5ddc9ac99159a5a24934b8e5`.

- PPC codegen unit tests #59 — run `48687045563`: **in_progress** na última consulta.
- Lint & Format Check #69 — run `48687045965`: **in_progress** na última consulta.
- Não considerar a alteração validada até os dois workflows terminarem com sucesso. Se houver falha, obter o log, corrigir apenas o erro demonstrado e repetir a CI.

### Auditoria de SEH/FPSCR e limites

- `src/codegen/function_graph.cpp` implementa o wrapper SEH e restauração do frame por meio de `ctx.r12`/ `ctx.r31`; `FunctionGraph::markFuncletRegisterSharing()` identifica funclets a partir das tabelas de escopo.
- `src/codegen/builders/context.cpp` faz os acessores de GPR/FPR/VMX e CR/CTR/XER/reservation passarem por `ShouldLocalizeRegister` ou pelos novos helpers. Os temporários `temp`, `vTemp`, `env` e `ea` continuam locais.
- FPSCR é acessado diretamente por `ctx.fpscr` nos caminhos de flush mode e nos hooks; não foi encontrado um accessor local equivalente no trecho auditado. VSCR ainda requer busca/auditoria específica antes de declarar cobertura.
- Esta etapa ainda não testa a saída C++ gerada para FPR, VMX, CR, CTR, XER e reservation individualmente. Os novos testes verificam as políticas puras que os acessores usam; somente GPR possui teste de emissão de código gerado neste momento.
- Não ativar `context_backed_registers` no manifesto Android ainda. A auditoria de SEH/funclets, FPSCR/VSCR e compilação real do código gerado continua pendente.
- Os testes de branches interiores `b` e `bc` ainda esperam `Unresolved branch`; dispatcher e entradas alternativas continuam sem implementação funcional completa.
- Nenhuma alteração foi feita no repositório Project-VeronicaX nesta etapa além deste registro documental. Nenhum APK foi gerado. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: repositório `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


## 2026-12-11 — correção de formatação após CI do SDK

Repositório de trabalho: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Resultado da CI do commit `098b2b0b3fb7b2bd5ddc9ac99159a5a24934b8e5`

- PPC codegen unit tests #59 (run `48687045563`): **success**.
- Lint & Format Check #69 (run `48687045965`): **failure**, exclusivamente no passo `Check C/C++ formatting`.
- O log apontou desalinhamentos de formatação em `src/codegen/builders/builder_context.h` (helpers FPR/VMX) e `src/codegen/builders/context.cpp` (chamada `ShouldLocalizeVmx`). Os testes PPC não falharam.

### Correções enviadas

- `2327ed05121c5e521e8945186094c7697d683899`: ajuste clang-format dos helpers de registradores em `builder_context.h`.
- `5bb5b1e83be0227baab05c286ff0c864bdd6619d`: ajuste de alinhamento da chamada VMX em `context.cpp`.

### CI após correção

Para o commit `2327ed05121c5e521e8945186094c7697d683899), foram iniciados:
- PPC codegen unit tests #60 — run `48693018214`.
- Lint & Format Check #70 — run `48693018278`.

Ambos estavam `in_progress` na última consulta. Atenção: os workflows foram associados ao commit do primeiro ajuste; a alteração subsequente `5bb5b1e` também precisa ser incluída na validação final. Não declarar Lint aprovado até confirmar que o commit atual da branch passou pelo format check.

Nenhuma mudança foi feita na branch `save-state-frame-prototype`. Nenhum APK foi gerado. A implementação Android ainda não foi iniciada; esta etapa continua restrita à validação do SDK e das regras de registradores PPC.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### 2026-12-11 — segundo ajuste de clang-format e nova validação

A execução Lint #71, associada ao commit `5bb5b1e83be0227baab05c286ff0c864bdd6619d`, ainda falhou no helper `builder_context.h`. O log apontou desalinhamento dos operandos nas expressões FPR/VMX; a chamada VMX em `context.cpp` não voltou a aparecer como erro.

Foi enviado o commit `652540a9670496d1f8dc344f98cd6a70dab6c140` para alinhar as expressões FPR/VMX conforme o diagnóstico do clang-format.

- Lint & Format Check #72 — run `48693111113`: **queued** na última consulta.
- PPC tests #61 — run `48693024489`: ainda `in_progress` na última consulta; esse run foi criado antes do último ajuste de formatação e não substitui a validação do commit atual.
- A CI precisa ser consultada novamente. Não declarar aprovado até o Lint #72 terminar com sucesso e haver testes PPC executados para o código final.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Atualização de CI — correção adicional de formatação

A consulta posterior confirmou:

- PPC codegen unit tests #61 (run `48693024489`): **sucesso**, incluindo compilação e execução dos testes C++.
- Lint & Format Check #72 (run `48693111113`): **falhou**. O log apontou exclusivamente desalinhamento das continuações nas expressões dos helpers FPR/VMX em `src/codegen/builders/builder_context.h`.
- Corrigi o recuo dessas linhas e enviei o commit `110328d6668e0bb698c27561946f510d4566d4fe` para `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

Na última consulta, ainda não havia execução de workflow associada ao commit `110328d`; portanto, a correção **não está validada**. A próxima ação é consultar o GitHub Actions desse commit, confirmar o Lint e executar/confirmar os testes PPC sobre o mesmo estado final. Não integrar a mudança ao projeto Android nem gerar APK nesta etapa.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### CI — commit `110328d6668e0bb698c27561946f510d4566d4fe`

- Lint & Format Check #73 — run `48695843117`: o passo `Check C/C++ formatting` falhou. O log aponta quatro linhas (45, 52, 53 e 54) em `src/codegen/builders/builder_context.h`.
- PPC codegen unit tests #63 — run `48695843021`: ainda em execução na última consulta; não declarar resultado.
- A tentativa de correção anterior não resolveu a formatação. Próxima ação: obter/aplicar a saída exata do clang-format configurado pelo repositório (Google style, ColumnLimit 100, ContinuationIndentWidth 4, AlignOperands Align) e validar novamente. Evitar novas alterações manuais por tentativa e erro.
- Nenhuma integração Android ou geração de APK ocorreu. A branch `save-state-frame-prototype` continua intocada.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, `CONTINUATION.md`.


## 2026-12-11 — diagnóstico exato e correção de clang-format no SDK

Repositório SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- O workflow temporário de diagnóstico finalmente executou no commit `49c930e9a4cb4fc61d369ee8ed91bf9fd2f9d0f2` (Temporary Format Diagnostic #1, run `48701490478`).
- A saída real do `clang-format 20.1.8` mostrou somente três ajustes de quebra/alinhamento nas expressões de `ShouldLocalizeFpr` e `ShouldLocalizeVmx` em `src/codegen/builders/builder_context.h`. O Lint #74 (run `48701490417`) falhou apenas no passo de formatação; os testes PPC #64 (run `48701490301`) passaram.
- Aplicada a saída exata do formatador no commit `9b6180c9e51e038f33542a755500b3c017c77893`.
- Removido o workflow temporário `.github/workflows/format-diagnostic.yml` no commit `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.
- CI disparada para o commit da correção: Lint & Format Check #75 (run `48807845307`) e PPC codegen unit tests #65 (run `48807845334`). Na última consulta ambos estavam `in_progress`; portanto, a correção ainda não está validada.
- O commit de limpeza também disparou Lint & Format Check #76 (run `48807857190`), ainda `in_progress` na última consulta. O workflow temporário foi removido do branch.
- Nenhuma mudança funcional foi feita nesta etapa; nenhum APK foi gerado. A branch `save-state-frame-prototype` permanece intocada.

Próxima ação: consultar os runs #75/#65 e #76 até conclusão. Se passarem, registrar a CI aprovada; se falharem, corrigir somente o erro efetivamente indicado. Depois retomar a auditoria de registradores/SEH/VSCR e a implementação de branches interiores, sem ativar prematuramente context-backed no manifesto Android.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Resultado final da CI — 2026-12-11

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- Lint & Format Check #75, run `48807845307`, commit `9b6180c9e51e038f33542a755500b3c017c77893`: **success**. Todos os passos passaram, incluindo clang-format 20.1.8, pins Vulkan e testes de scripts.
- PPC codegen unit tests #65, run `48807845334`, mesmo commit: **success**. Configuração, build de `unit_tests`/`ppc_tests` e execução dos testes passaram.
- Lint & Format Check #76, run `48807857190`, commit de remoção do workflow temporário `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`: **success**. Confirma que o branch sem o workflow temporário também passa no lint.

A correção de formatação está validada; não houve mudança funcional nos helpers nesta etapa. Os resultados não comprovam suporte completo a branches interiores nem integração Android/APK.

Próximo trabalho: retomar a auditoria de registradores auxiliares (VSCR/FPSCR), SEH/funclets e a implementação de entrada/dispatch para branches interiores. Manter `context_backed_registers` desativado no manifesto Android até concluir essas verificações. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


## 2026-12-11 — auditoria direta do código de context-backed e funclets

SDK inspecionado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

### Código confirmado

- `src/codegen/builders/context.cpp`: os acessores `r()`, `f()`, `v()`, `cr()`, `ctr()`, `xer()` e `reserved()` retornam campos `ctx.*` quando `emitCtx.contextBackedRegisters` está ativo; caso contrário, aplicam as regras de localização configuradas. Os temporários `temp`, `vTemp`, `env` e `ea` continuam locais.
- `src/codegen/builders/builder_context.h`: os helpers de política GPR/FPR/VMX continuam isolados e testáveis; a política de FPR/VMX considera os registradores não voláteis e `sharesRegisters()`.
- `src/codegen/function_graph.cpp`: `markFuncletRegisterSharing()` obtém handlers/filtros SEH e ações de unwind/handlers C++ a partir das tabelas de exceção; reúne os intervalos dos funclets e marca os nós contidos nesses intervalos com `setSharesRegisters(true)`. A intenção documentada é preservar o frame/registradores não voláteis herdados do owner.
- A inspeção confirma a implementação do algoritmo de marcação, mas ainda não comprova quando ele é chamado em relação à descoberta, geração e selagem das funções. Essa ordem precisa ser rastreada antes de confiar na proteção de funclets.
- O trecho de `function_graph.cpp` não contém acessos a FPSCR/VSCR; a emissão do wrapper/função aparece em outra parte do SDK. Não há evidência suficiente nesta inspeção para declarar VSCR auditado ou FPSCR completamente seguro em todos os caminhos.

### Próxima ação técnica

1. Rastrear todos os chamadores de `markFuncletRegisterSharing()` e confirmar que a marcação ocorre após a descoberta das funções/escopos e antes da geração/decisão de localização dos registradores.
2. Localizar e auditar todos os caminhos de leitura/escrita de FPSCR e VSCR, incluindo hooks e helpers VMX; acrescentar testes apenas onde a semântica estiver demonstrada.
3. Manter `context_backed_registers` desativado no manifesto Android até concluir essa verificação e os testes de código gerado.
4. Retomar a entrada/dispatch de branches interiores; não há ainda suporte completo nem APK confirmado.

Nenhuma alteração funcional foi feita no SDK ou no projeto nesta auditoria. Nenhum APK foi gerado. A branch `save-state-frame-prototype` permanece intocada.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


### Complemento da auditoria — ordem Merge e registradores FP/VMX (2026-12-11)

- Arquivo `src/codegen/phase_merge.cpp`: `mergeAndSeal()` primeiro executa o loop de resolução de saltos pendentes; em seguida chama `graph.markFuncletRegisterSharing()`; só depois chama `graph.sealAllReady()`. Portanto, a marcação ocorre depois da fase de descoberta/resolução e antes da selagem dos nós prontos. É anterior à emissão do código, que ocorre no estágio posterior. Isso confirma a posição temporal pretendida para que `BuilderContext::localizeNonVolatiles()` veja `sharesRegisters()` ao gerar funclets.
- `src/codegen/builders/context.cpp`: `emit_set_flush_mode()` emite chamadas para `ctx.fpscr.enableFlushMode*()` / `disableFlushMode*()`; as instruções escalares FP chamam a variante FPU e operações VMX chamam a variante VMX.
- `src/codegen/builders/system.cpp`: `mffs` lê via `ctx.fpscr.loadFromHost()`; `mtfsf` escreve/mescla via `ctx.fpscr.storeFromGuest()`. Os hooks de meio de assembly também expõem `ctx.fpscr` diretamente.
- A busca nos builders `floating_point.cpp`, `vector.cpp`, `system.cpp` e `control_flow.cpp` não encontrou acesso explícito a VSCR. Portanto, não declarar VSCR coberto: falta localizar a estrutura PPC de contexto e determinar se VSCR é implementado, omitido ou tratado por helpers fora desses builders. Também falta verificar a semântica/implementação interna de FPSCR flush mode, não apenas os pontos de emissão.

Nenhum código funcional alterado; nenhuma compilação APK. Próximo foco: localizar definição/implementação de `PPCFPSCRRegister` e do contexto PPC, procurar VSCR no repositório inteiro e adicionar cobertura/testes quando houver caminho real demonstrado.


### Complemento da auditoria — definição PPC de FPSCR/VSCR (2026-12-11)

SDK verificado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

- `include/rex/ppc/context.h` contém a definição completa de `PPCFPSCRRegister` (`FPSCRRegister`) e o campo `PPCContext::fpscr`.
- A implementação FPSCR separa bits controlados pelo guest (`RoundMaskVal` e `FlushMask`) da política do host. `restoreGuestBits()` restaura apenas esses bits e preserva os demais bits do estado FP do host; `loadFromHost()` traduz o modo de arredondamento do host para o formato guest; `storeFromGuest()` traduz o modo guest para o host.
- `include/rex/platform/fpscr.h` possui implementação específica ARM64: usa `FPCR` via `mrs/msr`, mapeia o arredondamento e trata FZ/FZ16 como flush mask. A inicialização limpa os bits de habilitação de exceções FP do ARM para mantê-las desabilitadas.
- O contexto contém somente `uint8_t vscr_sat` comentado como flag de saturação para operações vetoriais; não há uma estrutura completa de VSCR neste cabeçalho.
- Busca direta nos builders `vector.cpp`, `system.cpp`, `floating_point.cpp` não encontrou leitura/escrita de VSCR nem uso de `vscr_sat`. Os builders examinados usam FPSCR para arredondamento/flush e para `mffs/mtfsf`; isso não demonstra implementação completa de VSCR.
- Portanto, VSCR permanece uma lacuna a confirmar contra as instruções VMX do jogo. Não adicionar suporte fictício nem ativar `context_backed_registers` com base apenas neste campo parcial.

Nenhum código funcional foi alterado nesta etapa; nenhum APK foi gerado. A branch `save-state-frame-prototype` permanece intocada.

Próxima ação: verificar o restante do contexto PPC (incluindo Save/Restore de estado e hooks), mapear as instruções VMX que leem/escrevem VSCR e, em paralelo, retomar o mecanismo de entrada/dispatch para branches interiores que hoje permanecem não resolvidos.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


### Auditoria de resolução de branches interiores — fluxo atual (2026-12-11)

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- `FunctionNode::tryResolveAsInternalLabel(target)` só aceita destinos contidos nos blocos já pertencentes à própria função (`containsAddress`) e então cria um label interno.
- `FunctionGraph::tryResolveFunction()` tenta resolver, nesta ordem: label interno da função atual; entrada exata de outra função; import. Se nenhum caso se aplicar, o salto permanece sem resolução.
- `FunctionGraph::classifyTarget()` classifica como interno apenas um destino dentro da função chamadora; como função apenas uma entrada exata conhecida; os demais destinos ficam `Unknown`.
- `build_b()` emite `goto` para labels internos e chamada/retorno para função/import. Para destino desconhecido fora do intervalo da função, tenta emitir chamada via `emit_function_call()`, que gera erro fatal se não houver CallTarget pré-resolvido.
- `build_bl()` exige destino classificado como função/import ou padrão PIC interno; destino desconhecido emite `REX_FATAL`.
- Consequência: um branch para endereço interior de outra função (não uma entrada registrada) não é resolvido por um dispatcher/alternate-entry. Também não é seguro simplesmente classificar qualquer endereço próximo como função: o SDK precisa provar fronteira/limite de bloco e preservar o estado PPC/LR/CTR.
- A árvore atual não contém um teste unitário dedicado de `FunctionGraph::classifyTarget` ou de branch interior; os testes PPC existentes são centrados em instruções e os cenários de branch do branch atual ainda esperam `Unresolved branch`. Não foi feita alteração funcional nesta etapa.

Próxima implementação deve começar por um teste reproduzível de destino interior em função distinta e definir explicitamente o contrato de entrada alternativa (contexto PPC compartilhado, endereço de retorno/LR, dispatch e ownership do bloco). Não alterar heurísticas de endereço nem manifesto Android antes desse contrato.

Nenhum APK gerado. `context_backed_registers` permanece desativado; branch `save-state-frame-prototype` não foi tocada.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.

### Preparação do teste de branches interiores — infraestrutura de testes (2026-12-11)

- Foi conferido `tests/unit/CMakeLists.txt` no SDK, branch `test/ppc-interior-branch-targets`: a suíte `unit_tests` inclui testes PPC de imports/stack e testes de codegen de writer/particionamento/stamps, mas não inclui arquivo de teste para `FunctionGraph`.
- Tentativas de localizar `tests/unit/ppc/CMakeLists.txt`, `tests/unit/ppc/function_graph_test.cpp` e `tests/unit/ppc/function_graph.cpp` retornaram 404; portanto, não existe evidência para assumir essa estrutura de diretórios.
- O cabeçalho `include/rex/codegen/function_graph.h` expõe `addFunction`, `addBlockToFunction`, `addUnresolvedJumpToFunction` e `tryResolveFunction`, que permitem construir um teste unitário direcionado sem depender do XEX do jogo. Ainda é necessário verificar os construtores/estado de `FunctionNode`, tipos `Block` e as dependências de link antes de escolher o arquivo e escrever o teste.
- Nenhuma alteração funcional ou de teste foi feita no SDK nesta etapa. Nenhum APK foi gerado. `context_backed_registers` permanece desativado e `save-state-frame-prototype` permanece intocada.

Próximo passo: inspecionar os testes Catch2 existentes e os tipos `Block`/`FunctionNode`; então adicionar um teste que registre duas funções, marque blocos válidos e crie um branch cujo destino esteja dentro do intervalo da segunda função, mas não em sua entrada. O teste deve demonstrar o resultado atual e orientar a definição de alternate entry/dispatcher antes de qualquer mudança de produção.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.

### Correção de inventário — testes de branch interior já existentes no SDK (2026-12-11)

- A inspeção completa de `tests/unit/codegen/codegen_writer_test.cpp` revelou que o SDK já contém `InteriorBranchFixture` e testes explícitos para branches a endereço interior de outra função.
- O teste `Unconditional branch to another function's interior is currently unresolved` usa `b +8` de `0x82000000` para `0x82000008`, sendo este o segundo bloco/instrução da função iniciada em `0x82000004`. Verifica a emissão da mensagem `Unresolved call from 0x82000000 to 0x82000008`.
- O teste `Conditional branch to another function's interior is currently unresolved` usa `beq +8` para o mesmo destino e verifica `Unresolved branch from 0x82000000 to 0x82000008`.
- O mesmo arquivo contém teste da transferência PPC para `b` e `bc`, incluindo destino de branch, condição não tomada e sinalização de escrita em LR.
- Portanto, a anotação anterior de que não havia teste dedicado estava incompleta: o teste não fica em arquivo próprio de FunctionGraph, mas já existe no teste de integração do CodegenWriter. Não criar duplicatas.
- O fixture constrói duas funções: uma função de origem com 4 bytes e função-alvo com 8 bytes; o destino interior é `base + 4` da função-alvo. Ambas são descobertas e seladas antes de chamar `CodegenWriter::write(true)`.
- Nenhuma alteração funcional foi feita no SDK. A inspeção foi estática; não foi executado CI nesta etapa. Nenhum APK gerado.

Próxima ação: rastrear `CodegenWriter`/emissão e `FunctionGraph::classifyTarget` para descobrir se o endereço interior está sendo descartado por falta de ownership de bloco ou por ausência de representação de alternate entry. A solução precisa manter o destino como fluxo de execução PPC com o mesmo contexto, e não transformá-lo automaticamente em chamada de função.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.

### Rastreamento da emissão — por que o branch interior falha (2026-12-11)

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- `FunctionGraph::classifyTarget()` só reconhece import, entrada exata de função, destino dentro da própria função chamadora, ou `Unknown`. Não consulta `getFunctionContaining(target)` para reconhecer que o destino pertence a outra função.
- `tryResolveFunction()` tenta label interno da função de origem, entrada exata e import. Não tenta localizar a função proprietária do endereço interior.
- Em `build_b()`, `Unknown` fora do intervalo da função chamadora cai em `ctx.emit_function_call(target)`; como não há CallTarget para endereço interior, o caminho gera chamada não resolvida e retorno. Em `build_bl()`, `Unknown` gera fatal de chamada não resolvida.
- `FunctionNode::emitCpp()` coleta labels a partir de branches, mas emite instruções percorrendo somente os blocos pertencentes àquele FunctionNode. Portanto, adicionar apenas um label no chamador não emite o código que está no bloco da função-alvo.
- A falha não é apenas ausência de classificação: falta uma representação de entrada alternativa no proprietário do bloco e uma forma de encaminhar o fluxo para esse ponto sem perder o contexto PPC. Para branch sem LK, deve ser transferência de fluxo (não chamada com retorno); para branch com LK, o LR deve permanecer atualizado como o builder já faz.
- Não foi alterado código de produção. Nenhum teste foi executado nesta etapa; nenhuma compilação APK. O registro de teste anterior foi corrigido e complementado.

Próxima decisão técnica: avaliar se a entrada alternativa pode ser emitida como função/dispatcher dedicado que recebe o mesmo `PPCContext`, ou se o gerador precisa consolidar os blocos em uma unidade de fluxo compartilhada. Antes de implementar, verificar macros de chamada/definição de função e a convenção de `ctx` no runtime; não resolver com chamada comum sem confirmar a semântica de retorno.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.

### Auditoria do despacho PPC e contexto — entradas alternativas (2026-12-11)

SDK consultado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- O runtime contém `rex::runtime::FunctionDispatcher` em `include/rex/system/function_dispatcher.h` e `src/system/function_dispatcher.cpp`. A tabela registra ponteiros `PPCFunc*` por endereço de convidado; `GetFunction(guest_address)` faz lookup exato. Logo, o dispatcher atual não resolve automaticamente endereços interiores.
- `PPCContext` é o estado arquitetural compartilhado; `FunctionDispatcher::Execute` obtém o contexto da thread e chama a função PPC registrada. `ExecuteTrap` salva/restaura o contexto completo, portanto não serve como substituto para uma transferência de fluxo normal.
- `include/rex/codegen/function_types.h` documenta `EmitContext::contextBackedRegisters`: mantém registradores PPC arquiteturais em `PPCContext` em vez de variáveis C++ locais, necessário quando execução pode retomar em outro PC. O padrão é false para preservar a geração existente.
- `PPCContext` contém registradores arquiteturais e `last_indirect_target`; o dispatcher usa este último para reportar endereço inválido. O cabeçalho `include/rex/ppc/function.h` fornece wrappers de tradução de chamadas host/PPC, mas não define por si só um protocolo de entrada alternativa de bloco.
- Consequência: o mecanismo mais promissor é registrar uma entrada gerada por bloco/endereço que receba o mesmo `PPCContext` e base de memória, e garantir que a função de origem emita transferência para essa entrada sem retorno para `b`. Para `bl`, preservar o LR atualizado e retornar ao chamador. Porém, isto depende de ativar/garantir armazenamento em contexto para todos os registradores vivos entre os blocos, além de definir o contrato de ABI do novo trampoline.
- Não há alteração de código nesta etapa. Não foi executado CI, nem compilação Android/APK. `contextBackedRegisters` permanece desativado globalmente; branch de Save Game permanece intocada.

Próxima etapa segura: inspecionar o template de funções geradas e o caminho de registro das funções no módulo para confirmar assinatura exata de `PPCFunc`, macros de definição e capacidade de registrar múltiplos endereços apontando para entradas geradas. Só então implementar um protótipo mínimo com teste de estado PPC/LR e branch condicional e incondicional.

Local do registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Auditoria de ABI gerada e registro de endereços interiores — 2026-12-11

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD consultado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

- A assinatura real de função recompilada está em `include/rex/ppc/func.h`: `using PPCFunc = void(PPCContext& ctx, uint8_t* base)`. As macros `REX_FUNC`, `REX_EXTERN` e `DEFINE_REX_FUNC` usam a mesma ABI: referência ao contexto PPC e ponteiro para a base da memória convidada.
- Correção importante da auditoria anterior: embora `GetFunction(address)` faça lookup exato, o dispatcher permite registrar vários endereços dentro da faixa de código do módulo. `FunctionDispatcher::SetFunction` valida apenas se o endereço está em uma faixa registrada e grava o ponteiro no mapa exato; o teste existente `FunctionDispatcher: UnregisterModule clears pool and slots` já registra um endereço e um thunk separadamente. Assim, a tabela pode apontar endereços alternativos para funções PPC distintas; não é necessário que cada endereço seja uma entrada original de função.
- O template `resources/templates/codegen/register_cpp.inja` gera chamadas `registrar->SetFunction(endereço, função)` para a lista de funções do módulo. Para entradas interiores, o gerador precisará acrescentar as entradas alternativas à lista/saída de registro; o runtime já possui a interface necessária para aceitar os endereços, desde que estejam dentro da faixa de código do módulo.
- `FunctionNode::emitCpp()` em `src/codegen/function_graph.cpp` emite uma função C++ por FunctionNode, percorre somente os blocos pertencentes àquele nó e declara variáveis locais C++ para os registradores que foram localizados. Um label adicional não basta para expor o bloco interior como função independente.
- `EmitContext::contextBackedRegisters` em `include/rex/codegen/function_types.h` e `ShouldLocalizeRegister/ShouldLocalizeGpr/Fpr/Vmx` em `src/codegen/builders/builder_context.h` confirmam que o modo context-backed impede a localização de registradores arquiteturais em variáveis C++ locais. É uma condição necessária para retomar a execução em outro ponto, mas ainda precisa de testes para CR, CTR, XER, reserved, FPSCR e todos os bancos GPR/FPR/VMX usados pelo código.
- Portanto, a arquitetura candidata fica mais concreta: gerar uma entrada alternativa com assinatura `PPCFunc` para cada destino interior comprovado como início de bloco válido, emitir o código desse bloco com estado PPC context-backed e registrar endereço→função pelo mecanismo de módulo já existente. A transferência originada por `b` deve ser tail transfer/sem retorno; `bl` deve manter o LR calculado e ter semântica de chamada/retorno. Não usar `ExecuteTrap` para esse fluxo.
- Ainda não há prova de que qualquer endereço interior seja seguro: só destinos alinhados e confirmados como início de bloco/instrução descoberto podem ser elegíveis. Não generalizar para endereços arbitrários dentro do intervalo da função.

Nenhum código de produção ou teste foi alterado no SDK nesta etapa; não foi executado CI nem build Android. Nenhum APK foi gerado. `context_backed_registers` continua desativado globalmente e o trabalho de Save Game/cheats não foi tocado.

Próximo passo: desenhar e testar a emissão de uma entrada alternativa para o fixture já existente em `tests/unit/codegen/codegen_writer_test.cpp`, usando o destino interior `0x82000008). Primeiro cobrir transferência incondicional, branch condicional tomado/não tomado, LR para `bl` e persistência de registradores entre entrada original e alternativa. Só depois integrar o registro no template gerado.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md` na raiz.


### Contrato de transferência PPC e preparação do teste de entrada alternativa — 2026-12-11

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- Reabertos os testes existentes em `tests/unit/codegen/codegen_writer_test.cpp`: o fixture `InteriorBranchFixture` já constrói o cenário exato, com função de origem de 4 bytes em `0x82000000`, função-alvo em `0x82000004` e destino interior `0x82000008`. Os testes atuais verificam a saída fatal/unresolved; portanto, a base para converter esses testes em expectativas de entrada alternativa já está pronta.
- A inspeção de `src/codegen/builders/control_flow.cpp` confirma a semântica atual: `build_b()` trata destino classificado como Function/Import como chamada seguida de `return`; destino Unknown fora da função também cai em chamada não resolvida. `build_bl()` grava `ctx.lr = CIA + 4` antes de classificar o destino e, se Unknown, gera fatal. O builder de `bl` já atualiza LR antes do encaminhamento, o que deve ser preservado no futuro caminho alternativo.
- `EmitContext::contextBackedRegisters` é copiado de `RecompilerConfig::contextBackedRegisters` em `CodegenWriter::write()`. Os helpers `ShouldLocalizeGpr/Fpr/Vmx` em `src/codegen/builders/builder_context.h` só permitem variáveis locais quando context-backed está desligado. Assim, o modo de contexto é uma política de emissão por geração, não uma propriedade automaticamente aplicada só ao bloco alternativo. Não ativá-lo globalmente sem medir impacto e testar a suíte de geração.
- O template `resources/templates/codegen/register_cpp.inja` registra apenas as funções contidas em `functions` por `registrar->SetFunction(address, name)`; o writer constrói essa lista a partir dos FunctionNodes. Uma implementação completa precisará representar as entradas alternativas no modelo de saída do writer/template, além de emitir os corpos de bloco correspondentes. O dispatcher pode registrar os endereços, mas não cria os trampolins nem os corpos C++.
- Semântica que os testes de produção devem impor: `b` para entrada alternativa transfere o controle sem retorno ao ponto de origem; `bc` só transfere quando a condição é satisfeita e, quando não tomada, continua em CIA+4; `bl` grava LR=CIA+4 antes de transferir e deve retornar ao fluxo chamador quando o bloco-alvo terminar em `blr`. Os registradores PPC vivos precisam estar compartilhados via `PPCContext` na fronteira.

Nenhum código foi alterado e nenhum teste/CI foi executado nesta etapa de inspeção. Nenhum APK foi gerado. Próximo passo de implementação: adicionar representação explícita de entradas alternativas derivadas de destinos que correspondam a início de bloco validado, gerar um corpo de entrada que execute a partir desse bloco com contexto compartilhado e acrescentar o registro address→PPCFunc ao template; então converter os dois testes atuais de unresolved para testes de comportamento gerado e adicionar o caso `bl`.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Auditoria do corpo C++ e limites da entrada alternativa — 2026-12-11

SDK consultado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD confirmado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

- Reaberto `include/rex/codegen/function_node.h` e o corpo de `FunctionNode::emitCpp()` em `src/codegen/function_graph.cpp`. A emissão atual cria uma única função `DEFINE_REX_FUNC` por FunctionNode e percorre sequencialmente todos os blocos pertencentes ao nó. Os labels são recolhidos a partir das instruções, tabelas de salto e hooks, mas o corpo emitido continua limitado aos blocos do próprio nó.
- O gerador mantém variáveis locais de compilação em `RecompilerLocalVariables`; a emissão inclui locais para CTR, XER, reservation, CR e registradores escalares/vetoriais conforme a política de localização. Logo, não basta criar uma segunda função com o mesmo corpo e mudar o primeiro endereço: é necessário garantir que o estado arquitetural usado após a entrada alternativa esteja em `PPCContext`, e verificar separadamente temporários/estado auxiliar do gerador.
- `PPCContext` inclui GPR, LR, CTR, XER, reservation, CR, FPSCR, flag `vscr_sat`, FPR e VMX. O cabeçalho confirma os campos disponíveis; isso não prova, por si só, que todos os builders leem/escrevem todos esses campos quando a geração está em modo context-backed.
- A ABI `PPCFunc(PPCContext&, uint8_t*)` e o registro exato por endereço via `SetFunction` estão confirmados. O dispatcher não oferece um mecanismo de continuação de bloco: a entrada alternativa terá de ser um corpo C++ gerado real. Também é necessário definir como a transferência de `b` evita retornar à origem; uma chamada C++ comum seguida de retorno não preserva a semântica de branch.
- A revisão dos templates confirmou que `register_cpp.inja` e `init_cpp.inja` só recebem a lista atual de funções. O writer precisa estender o modelo de dados/declarações/arquivos de código para registrar entradas alternativas; alterar apenas o template não cria os corpos.

**Decisão desta etapa:** não fazer uma alteração parcial que apenas classifique o destino interior como função ou registre um ponteiro inexistente. Ainda faltam o contrato de transferência sem retorno para `b`, a estratégia para emitir blocos alcançáveis a partir do destino, a preservação de estado auxiliar e os testes de equivalência para `b`, `bc` e `bl`. O fixture `InteriorBranchFixture` existente permanece a base correta para esses testes.

Nenhum código de produção/teste foi alterado no SDK; nenhum CI, build Android ou APK foi executado. `context_backed_registers` continua desativado globalmente. A branch de Save Game/cheats não foi tocada.

Local deste registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Auditoria de temporários locais e início real da entrada alternativa — 2026-12-11

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD consultado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

- A emissão final de `FunctionNode::emitCpp()` declara, conforme o uso detectado pelos builders, locais arquiteturais (`ctr`, `xer`, `reserved`, `crN`, `rN`, `fN`, `vN`) e temporários (`env` do tipo `PPCContext`, `temp`, `vTemp`, `ea`). O modo context-backed desativa a localização de GPR/FPR/VMX/CR/CTR/XER/reservation por meio da política de builders, mas não transforma os temporários em estado persistente.
- Os temporários `temp`, `vTemp` e `ea` são scratch de emissão; não se deve presumir que possam atravessar uma transferência entre funções. A variável `env` representa um contexto de salvamento e precisa de tratamento separado nos padrões de `setjmp/longjmp`; não pode ser descartada ou recriada indiscriminadamente quando a entrada alternativa atravessa esse fluxo.
- A tabela do dispatcher armazena `PPCFunc*` em lookup exato. `SetFunction` valida o endereço contra os intervalos registrados do módulo e grava o ponteiro na tabela da memória; isso confirma que o runtime comporta um mapeamento alternativo, mas não define como o código gerado inicia no bloco interior.
- O writer atualmente gera um corpo por FunctionNode e depois particiona esses corpos em arquivos. Os templates de declaração/registro são alimentados pelo conjunto de funções original. Uma entrada alternativa exigirá mudanças coordenadas no modelo de saída, declarações, emissão de corpo e registro, não apenas no classificador de branches.
- A emissão atual percorre blocos em ordem e gera labels para destinos reconhecidos. Para iniciar um corpo alternativo no endereço interior, não basta reutilizar o corpo integral com uma chamada comum: isso começaria na entrada original; também não basta reordenar blocos sem preservar fallthrough, branches, jump tables, hooks e SEH.

**Resultado:** ainda não há um protótipo seguro de entrada alternativa. A implementação precisa separar o corpo compartilhado de bloco da função-raiz, ou introduzir um mecanismo explícito de entrada/PC no código gerado. A primeira prova deve ser o fixture existente em `tests/unit/codegen/codegen_writer_test.cpp`, incluindo as instruções após o endereço interior, e precisa demonstrar que a entrada alternativa não executa o prefixo da função-alvo. O caminho de `setjmp/longjmp` deve permanecer inalterado até haver teste específico.

Nenhum código de produção ou teste foi alterado; nenhum CI, build Android ou APK foi executado. `context_backed_registers` permanece desativado globalmente. O trabalho de Save Game/cheats permanece intocado.

Local: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Avaliação do primeiro protótipo de entrada interior — 2026-12-11

SDK examinado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

O código de `FunctionNode::emitCpp()` confirma que:
- A primeira passagem recolhe labels de branches, switch tables, hooks e jump tables.
- A segunda passagem emite todos os blocos em ordem de endereço, colocando labels antes das instruções-alvo reconhecidas.
- As declarações de registradores localizados e scratch (`env`, `temp`, `vTemp`, `ea`) são emitidas antes do corpo de instruções.
- `FunctionNode` ainda não tem API para emitir uma segunda função a partir de um endereço/bloco específico.

**Hipótese de protótipo a validar, ainda não implementada:** emitir uma segunda função com o mesmo conjunto de blocos, forçando um label no endereço interior e começando com um salto C++ para esse label; o branch `b` chamaria essa entrada alternativa e retornaria da função de origem quando o bloco-alvo executasse seu retorno PPC. Isso pode preservar a semântica de tail transfer se o retorno do bloco-alvo encerrar a cadeia corretamente, mas há um risco de C++: saltar para um label pode atravessar inicializações automáticas emitidas dentro do corpo. Também é necessário garantir que a entrada alternativa não dependa de valores mantidos em variáveis locais da entrada original; por isso o protótipo deve forçar contexto PPC para os registradores arquiteturais.

Antes de adotar essa hipótese, devem ser inspecionados os builders que emitem declarações/escopos e os padrões de SEH, hooks, jump tables e `setjmp/longjmp`. O teste deve compilar o C++ gerado, não apenas procurar strings, e provar que o prefixo anterior ao destino não é executado. Se houver salto sobre inicialização C++ ou dependência de scratch/SEH, abandonar a abordagem de `goto` inicial e implementar uma estrutura de blocos/dispatcher explícita.

**Status:** nenhum código de produção ou teste foi modificado; nenhum CI, build Android ou APK executado. A hipótese foi registrada como proposta de experimento, não como solução concluída. `context_backed_registers` segue desativado globalmente; branch de Save Game/cheats intocada.

Registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, `CONTINUATION.md`.


### Continuação da auditoria de transferência para entrada interior — 2026-12-11

Arquivos do SDK consultados em `test/ppc-interior-branch-targets`: `src/codegen/builders/builder_context.h`, `src/codegen/function_graph.cpp`, `include/rex/codegen/function_node.h`, `src/codegen/builders/control_flow.cpp`, `src/system/function_dispatcher.cpp` e templates de registro/declaracões.

**Resultado: não aprovar a hipótese simples de duplicar a função e iniciar com `goto loc_X`.**

Razões verificadas:
1. `FunctionNode::emitCpp()` gera um único corpo por nó, com labels e blocos ordenados por endereço. As declarações dos registradores locais e temporários são montadas a partir de uma análise da função inteira; não existe hoje uma rotina de emissão limitada a um bloco/endereço.
2. A política `context_backed_registers` pode manter GPR/FPR/VMX/CR/CTR/XER/reservation no `PPCContext`, mas não converte `env`, `temp`, `vTemp`, `ea` em estado persistente. Portanto, não basta ligar essa opção para garantir retomada arbitrária no meio do corpo.
3. `build_b()` trata chamadas a outra função como chamada C++ seguida de `return`; branches internos usam `goto`. Se cada bloco/entrada alternativa for transformado em função C++ e blocos saltarem uns para os outros por chamadas normais, loops e ciclos entre blocos podem crescer a pilha C++ indefinidamente. O runtime dispatcher também executa a função registrada de forma síncrona; não oferece, no código consultado, uma continuação/tail-dispatch sem crescimento de pilha.
4. O dispatcher permite registrar ponteiros em endereços exatos e aceita endereço no intervalo do módulo, mas `GetFunction` só resolve correspondência exata. Isso não fornece por si só uma máquina de estados/PC nem corrige a emissão de blocos.
5. A emissão possui tratamento especial de SEH, hooks, jump tables e padrões de `setjmp/longjmp`; a separação por bloco precisa preservar esses comportamentos. Ainda não foi demonstrado que um `goto` gerado pode atravessar todas as declarações/escopos C++ sem violar regras de inicialização.

**Direção arquitetural recomendada para o próximo protótipo:** um dispatcher explícito de blocos/PC (por exemplo, loop que seleciona o bloco atual e executa uma unidade de bloco, com transferências atualizando o PC em vez de empilhar chamadas C++). Antes de codificar, definir como o estado temporário de instrução e os efeitos de hooks/SEH são tratados nas fronteiras; não assumir que scratch local possa atravessar blocos. A alternativa de função por bloco só é aceitável se a transferência for comprovadamente sem crescimento recursivo de pilha.

**Próxima prova:** ampliar o fixture existente com ciclo de dois blocos/duas entradas e testar execução repetida sem crescimento da pilha, além de provar que o destino interior não executa o prefixo. Compilar o C++ gerado e executar testes de comportamento para `b`, `bc` tomado/não tomado e `bl` com LR/retorno. Manter SEH/`setjmp/longjmp` como casos separados até haver testes específicos.

Nenhum código de produção/teste foi alterado; nenhum CI, build Android ou APK foi executado. `context_backed_registers` segue desativado globalmente; branch de Save Game/cheats permanece intocada.

Registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, `CONTINUATION.md`.


### Auditoria da estrutura de blocos e viabilidade do dispatcher — 2026-12-11

Nova inspeção da branch SDK `marcuscastrooutlok-web/rexglue-sdk:test/ppc-interior-branch-targets` confirmou:

- `Block` em `include/rex/codegen/function_types.h` contém somente `base` e `size`; não armazena predecessores, sucessores, terminador ou lista de instruções.
- `FunctionNode` mantém blocos, instruções decodificadas, labels, chamadas/tail calls e jump tables, mas não possui CFG explícito de arestas por bloco.
- `FunctionNode::emitCpp()` percorre os intervalos de bloco em ordem, decodifica cada instrução novamente e emite um único corpo C++ com labels. A análise de variáveis locais é acumulada durante a emissão das instruções e as declarações são colocadas antes do corpo.
- Os builders atuais expressam fluxo por construções C++ (goto, return, chamadas diretas/indiretas e switch). Em control_flow.cpp: b para função emite chamada e return; branches internos emitem goto; bl emite chamada normal; bctr com jump table emite switch com goto/chamada/return.
- Portanto, um dispatcher por blocos não pode ser adicionado apenas ao FunctionGraph: exige uma representação de terminadores/transições ou uma camada de emissão que converta sistematicamente todos os builders de controle em atualizações de PC/estado. O tipo Block atual não fornece essas arestas.
- EmitContext já possui contextBackedRegisters, mas essa política cobre registradores arquiteturais; temporários env, temp, vTemp e ea continuam sendo variáveis locais. A emissão também envolve hooks e, opcionalmente, SEH_TRY/handlers, que não podem ser removidos ou cruzados sem plano próprio.

**Conclusão de arquitetura:** o dispatcher necessário para branches a endereços interiores provavelmente precisa ser uma camada de execução por PC que abranja os blocos conectados e permita transferências entre funções sem retorno C++ intermediário. Uma implementação apenas local a cada função ainda não resolve b para interior de outra função mantendo o frame e LR. O design deve separar: (a) transição local de bloco dentro do mesmo frame PPC; (b) tail transfer para bloco pertencente a outro nó mantendo o frame e LR; (c) bl que cria retorno PPC normal; (d) retorno blr; (e) bctr/jump tables; (f) exceções e hooks.

**Próximo experimento seguro:** antes de editar builders, desenhar uma especificação pequena do protocolo de execução (estado de PC, resultado de bloco: Continue/Call/Return/TailTransfer/Trap, e quem mantém o frame PPC), então adaptar somente o fixture InteriorBranchFixture para validar o protocolo conceitual e a pilha. A fixture deve cobrir ciclo local, branch para interior de outro nó, bc tomado/não tomado e bl com LR. Não iniciar uma refatoração ampla sem esses testes e sem decidir o tratamento de SEH/temporários.

Nenhum código de produção ou teste foi alterado; nenhum CI, build Android ou APK foi executado. Configuração global context_backed_registers permanece desativada. Branch de Save Game/cheats permanece intocada.

Registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, `CONTINUATION.md`.


### Especificação preliminar do protocolo de fluxo PPC — 2026-12-11

A inspeção foi aprofundada em `src/codegen/builders/context.cpp`, `control_flow.cpp`, `builder_context.h`, `FunctionDispatcher` e na fixture `InteriorBranchFixture` da branch SDK `test/ppc-interior-branch-targets`.

**Comportamento real dos builders hoje:**
- `emit_function_call()` chama funções e imports diretamente como `name(ctx, base)`. Também contém semântica especial para `setjmp`/`longjmp` e helpers SEH.
- `emit_conditional_branch()` faz `goto` para label local; branch condicional para outra função chama a função e retorna quando a condição é verdadeira.
- `build_b()` emite chamada + `return` para função/import; `build_bl()` define LR e faz chamada normal sem retorno imediato; `blr` retorna do C++ atual.
- `bctr` com jump table usa `switch`; casos locais fazem `goto`, destinos de função fazem chamada e `return`.
- `FunctionDispatcher::Execute()` também chama o `PPCFunc` registrado diretamente e prepara/restaura LR e stack. `GetFunction()` é lookup exato; não existe hoje uma API de transferência de controle para endereço interior.

**Implicação para o protocolo:** uma enumeração de resultado isolada (Continue/Call/Return/TailTransfer/Trap) não basta se cada `PPCFunc` mantiver seu próprio estado temporário local. Para que `b` inter-função preserve o frame PPC sem empilhar uma chamada C++ e sem perder valores temporários, a execução precisa ter um dono de frame explícito. A hipótese mais consistente é um `PPCExecutionFrame`/estado de execução que carregue pelo menos PC guest, contexto arquitetural e estado de retorno PPC; unidades de bloco retornam um resultado tipado ao loop dono do frame. Chamadas `bl` empilham um retorno guest (LR/PC de continuação) ou entram em uma função chamada com protocolo equivalente; `blr` consome esse retorno. Branch `b`/tail transfer apenas troca PC dentro do mesmo frame. Imports e chamadas do host exigem uma transição `CallHost`/callback cuidadosamente definida.

**Protocolo candidato para prova, ainda não aprovado para produção:**
- `Continue(next_pc)`: segue para outro bloco no mesmo frame, sem chamada C++ recursiva.
- `CallGuest(target, return_pc)`: cria/ativa frame PPC chamado e registra retorno guest.
- `ReturnGuest`: retorna ao PC guest salvo pelo `bl`/LR conforme ABI PPC.
- `TailTransfer(target)`: troca PC dentro do mesmo frame, inclusive para interior de outro FunctionNode.
- `CallImport(target)` ou `CallHost(target)`: executa import/host e retoma no PC de continuação.
- `Trap(reason, guest_pc)`: destino não resolvido/inválido com diagnóstico preciso.

**Cuidados que bloqueiam implementação imediata:**
- `contextBackedRegisters` só garante persistência de registradores arquiteturais selecionados. Temporários gerados (`temp`, `vTemp`, `ea`, `env`) e estado de CSR ainda exigem análise de live ranges ou materialização por bloco.
- `setjmp`/`longjmp` dependem de salvar/restaurar `PPCContext` e estado de retorno; não podem ser tratados como uma chamada comum.
- SEH funclets podem compartilhar registradores localizados com o proprietário; o dispatcher precisa preservar essa semântica.
- Hooks podem retornar, saltar ou alterar o fluxo; jump tables e `bctr` precisam produzir transições equivalentes.
- O `FunctionDispatcher` público atual recebe apenas `PPCFunc` e não conhece unidades de bloco nem uma pilha de frames guest; integrar o novo mecanismo exigirá uma interface explícita entre codegen e runtime.

**Fixture existente:** `InteriorBranchFixture` já monta duas funções (chamador de 4 bytes e alvo de 8 bytes) e os testes atuais esperam falha para `b` e `beq` ao segundo word da segunda função. A fixture ainda não executa o C++ gerado; verifica texto emitido. Para validar sem crescimento de stack será necessário um teste de runtime/execução do dispatcher, não apenas uma asserção de string. Próximo passo é localizar a infraestrutura de testes de runtime e propor um teste unitário isolado do loop de frames antes de converter os testes de regressão atuais.

Nenhuma alteração no SDK, testes, runtime ou APK foi realizada nesta etapa. Nenhum CI/build foi executado. `context_backed_registers` permanece desativado; Save Game/cheats continua intocado.


### Mapeamento da infraestrutura de testes do runtime — 2026-12-11

Inspeção da branch SDK `test/ppc-interior-branch-targets` localizou uma infraestrutura de testes adequada para começar a prova isolada:

- `tests/unit/CMakeLists.txt` já compila `tests/unit/system/function_dispatcher_test.cpp` no executável `unit_tests`, linkado a `rexruntime`, `rexcodegen` e Catch2. Não é necessário criar um novo target de teste para uma primeira prova do runtime.
- `tests/unit/system/function_dispatcher_test.cpp` já cria `FunctionDispatcher`, `ThreadState`, `PPCContext`, registra funções C++ e testa dispatch/trap/restauração de registradores. É o local mais natural para testar uma nova primitiva de execução/transferência, caso a API pertença ao runtime.
- `FunctionDispatcher::Execute(ThreadState*, address)` atualmente faz lookup exato, ajusta stack e LR sentinela, chama um único `PPCFunc` e restaura stack/LR. `Execute` não implementa uma pilha de frames PPC guest nem loop de PC.
- `tests/unit/codegen/codegen_writer_test.cpp` contém a `InteriorBranchFixture` e os dois testes de regressão que atualmente esperam unresolved. A fixture só gera e inspeciona C++; não executa código recompilado. Os testes de semântica `EvaluateBranchTransfer` são puros e cobrem parte de `b`/`bc`, mas não provam execução ou pilha.
- `tests/unit/CMakeLists.txt` agrupa todos os testes de runtime e codegen no mesmo binário Catch2; os testes são descobertos por `catch_discover_tests` e recebem timeout de 60 segundos.

**Plano de prova revisado:** primeiro adicionar uma primitiva independente e pequena para o loop de PC/frame e seus testes em `function_dispatcher_test.cpp`, usando callbacks C++ simples que simulem blocos. Provar: (1) ciclo entre dois PCs por muitas iterações sem chamadas recursivas; (2) tail transfer para endereço interior mantendo o mesmo frame; (3) `CallGuest`/`ReturnGuest` com retorno ao PC seguinte; (4) `Trap` para PC desconhecido. Depois conectar essa primitiva ao codegen, convertendo os testes `InteriorBranchFixture` de expectativa unresolved para expectativa de transferência apenas quando o código gerado realmente usar a nova API. A prova simulada não substitui o teste de C++ gerado; ambos serão necessários.

**Limite importante:** essa etapa apenas mapeou a infraestrutura. Não alterou código, testes, workflow, runtime ou APK; nenhum teste foi executado. O HEAD da branch SDK precisa ser reconfirmado antes de qualquer patch. `context_backed_registers` permanece desativado e Save Game/cheats não foi tocado.


### Auditoria da execução real do FunctionDispatcher — 2026-12-11

SDK consultado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD confirmado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Arquivos lidos diretamente:
- `src/system/function_dispatcher.cpp`
- `include/rex/system/function_dispatcher.h`
- `include/rex/ppc/func.h`
- `include/rex/ppc/context.h`
- `include/rex/system/thread_state.h`
- `tests/unit/system/function_dispatcher_test.cpp`
- `tests/unit/CMakeLists.txt`
- `src/codegen/builders/control_flow.cpp`
- `src/codegen/builders/builder_context.h`

**Confirmação da execução atual:**
- `FunctionDispatcher::Execute(ThreadState*, address)` resolve um `PPCFunc*` por lookup exato, vincula o `ThreadState`, reserva espaço na stack PPC, define LR sentinela, chama diretamente `fn(*ctx, memory_->virtual_membase())` e restaura LR/stack.
- O dispatcher não mantém PC guest corrente, pilha de frames PPC, endereço de retorno guest ou loop de continuação.
- `PPCFunc` é somente `void(PPCContext&, uint8_t*)`; não retorna um resultado de fluxo.
- `PPCContext` contém registradores arquiteturais e `last_indirect_target`, mas não um PC/estado de continuação.
- `GetFunction` faz lookup exato; registrar um endereço interior não fornece por si só o corpo C++ correto para aquele endereço.
- Os testes existentes em `function_dispatcher_test.cpp` cobrem alocação/limpeza de thunks, registro de funções e restauração de contexto em traps. Não existe hoje uma API de execução por blocos que esses testes possam exercitar.

**Decisão sobre o primeiro protótipo:** não adicionar uma tabela de callbacks fictícia ao dispatcher apenas para provar um loop artificial. Isso testaria um mecanismo novo sem conexão com `PPCFunc`, builders ou código gerado e poderia dar falsa confiança. O teste de ciclo sem crescimento da pilha só será válido quando o caminho de execução real do código recompilado passar pelo novo protocolo.

**Bloqueio arquitetural concreto:** a menor implementação real precisa introduzir um contrato de execução com PC guest e resultado de transferência, integrar esse contrato ao tipo de unidade gerada e ao runtime, e converter os builders de fluxo (`b`, `bc`, `bl`, `blr`, `bctr`/indiretos) para produzir transições compatíveis. Também será necessário definir a propriedade do frame PPC e como chamadas guest/imports, temporários de emissão, hooks, SEH e `setjmp/longjmp` atravessam as fronteiras. A API atual não permite implementar somente o loop no dispatcher sem antes definir essa interface com o codegen.

**Próxima etapa correta:** desenhar a interface mínima entre código gerado e runtime (tipo de bloco executável, resultado de transição e proprietário do frame), usando a fixture `InteriorBranchFixture` como teste de aceitação. O primeiro teste deve executar código gerado de verdade, demonstrar um ciclo de dois blocos sem recursão C++, uma transferência para endereço interior sem executar o prefixo, e chamada/retorno PPC. Somente depois implementar a interface e converter os testes unresolved existentes. Manter SEH e `setjmp/longjmp` explicitamente fora do primeiro escopo, sem quebrar seus caminhos atuais.

Nenhum código do SDK, teste ou workflow foi alterado; nenhum teste/CI/build Android/APK foi executado. `context_backed_registers` permanece desativado globalmente. A branch de Save Game/cheats não foi tocada.


### Desenho da interface mínima entre codegen e runtime — 2026-12-11

SDK consultado: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD confirmado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Arquivos revistos nesta etapa:
- `include/rex/codegen/function_types.h`
- `include/rex/codegen/function_node.h`
- `src/codegen/codegen_writer.cpp`
- `include/rex/ppc/func.h`
- `include/rex/ppc/context.h`
- `include/rex/system/function_dispatcher.h`
- `src/system/function_dispatcher.cpp`
- `src/codegen/builders/control_flow.cpp`
- `tests/unit/system/function_dispatcher_test.cpp`

**Fatos confirmados no código:**
- `PPCFunc` é `void(PPCContext&, uint8_t*)`; não retorna resultado de fluxo.
- `EmitContext` já possui `contextBackedRegisters`, descrito como necessário quando execução gerada pode retomar em outro PC, mas isso cobre somente registradores arquiteturais.
- `Block` atualmente contém apenas `base` e `size`; não armazena terminador/arestas/continuação.
- `FunctionNode::emitCpp()` gera uma função C++ monolítica por nó.
- `CodegenWriter` registra uma entrada de função por nó e emite declarações, mapeamentos e arquivos por essa lista.
- `FunctionDispatcher::Execute` faz lookup exato e chama diretamente um `PPCFunc`; não mantém PC guest nem pilha de frames PPC.
- Builders de controle emitem `goto`, `return` e chamadas C++ diretas. `b` para outra função chama e retorna; `bl` chama normalmente após atualizar LR; `blr` retorna do C++ atual.

**Interface mínima proposta para avaliação (não implementada):**

1. Manter a ABI legada `PPCFunc` para imports, funções ainda não migradas e compatibilidade incremental.
2. Introduzir um tipo distinto de unidade gerada, conceitualmente `PPCBlockFunc`, que recebe um estado de execução/frame e retorna um resultado tipado. Não reutilizar `PPCFunc` com casts ou convenções implícitas.
3. O resultado de bloco deve distinguir, no mínimo:
   - `Continue(target_pc)`: próxima unidade no mesmo frame guest;
   - `CallGuest(target_pc, return_pc)`: chamada guest com retorno registrado;
   - `ReturnGuest`: consumir o retorno guest do frame;
   - `TailTransfer(target_pc)`: trocar PC sem criar novo frame;
   - `CallHost/import`: executar o caminho de import/host e retomar na continuação;
   - `Trap(reason, pc)`: destino ausente ou estado inválido.
4. O runtime deve possuir o loop de execução e a pilha de frames guest. `TailTransfer` atualiza o PC do frame atual; `CallGuest` cria um frame guest; retorno restaura a continuação. O ciclo entre blocos não pode usar chamadas C++ recursivas.
5. O estado arquitetural PPC deve estar materializado em `PPCContext` nas fronteiras de bloco. Scratch do gerador (`temp`, `vTemp`, `ea`) deve ser local ao bloco ou explicitamente spillado; nunca presumido persistente.
6. O codegen deve produzir mapa exato `guest_pc -> PPCBlockFunc` e metadados de bloco/terminador. Registrar um endereço interior só será permitido quando houver unidade gerada que comece exatamente nesse endereço.
7. Primeiro escopo de migração: blocos simples e branches diretos `b`, `bc`, chamadas `bl` e retorno `blr`. `bctr`/jump tables, imports complexos, hooks, SEH e `setjmp/longjmp` precisam de etapas e testes próprios; os caminhos legados devem continuar funcionando até cada caso ser migrado.

**Critérios de aceitação antes de qualquer implementação ampla:**
- Um ciclo real entre dois blocos executados muitas vezes sem crescimento da pilha C++.
- Uma transferência para endereço interior que inicia exatamente no bloco-alvo, sem executar o prefixo da função original.
- `bc` tomado e não tomado com destino/continuação corretos.
- `bl` atualiza LR e retorna à instrução seguinte; `blr` consome o retorno guest.
- PC não registrado gera trap determinístico, sem chamada inválida ou retorno silencioso.
- C++ gerado deve ser compilado e executado no teste; asserções sobre texto gerado isoladamente não bastam.

**Decisão desta etapa:** não alterar ainda `PPCFunc`, `PPCContext`, dispatcher, builders ou writer. A proposta define uma fronteira incremental e evita quebrar todas as funções geradas de uma vez, mas ainda requer revisão detalhada da ABI de imports/callbacks, do frame PPC e da compatibilidade de módulos antes do primeiro patch. Não adicionar uma tabela simulada de callbacks ao dispatcher.

Nenhum código de produção/teste foi alterado; nenhum teste/CI/build Android/APK foi executado. `context_backed_registers` continua desativado globalmente. Save Game/cheats permanece intocado.

Registro: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`, arquivo `CONTINUATION.md`.


### Revisão de compatibilidade: imports, callbacks e ABI legada — 2026-12-11

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

Arquivos consultados:
- `include/rex/system/function_dispatcher.h`
- `src/system/function_dispatcher.cpp`
- `include/rex/ppc/func.h`
- `include/rex/system/export_resolver.h`
- `src/system/export_resolver.cpp`
- `src/codegen/builders/context.cpp`
- `src/codegen/builders/control_flow.cpp`
- `resources/templates/codegen/register_cpp.inja`
- `resources/templates/codegen/funcs_h.inja`

**Compatibilidade confirmada:**
- `IModuleRegistrar::SetFunction`, `FunctionDispatcher::SetFunction/GetFunction`, a tabela por módulo e os thunks usam exclusivamente `PPCFunc*`.
- O registro gerado inclui entradas de funções e imports; o template chama `registrar->SetFunction(address, function)`. A ABI não é apenas um detalhe interno do codegen.
- Chamadas diretas geradas a funções/imports usam a assinatura comum `name(ctx, base)`.
- O caminho de chamada indireta resolve um `PPCFunc*` por endereço guest e o invoca. Portanto, alterar globalmente `PPCFunc` quebraria também chamadas indiretas, thunks e módulos DLL.
- `ExportResolver` resolve metadados de exports por nome/ordinal; não fornece por si só uma interface de continuação PPC. Imports continuam sendo funções host com ABI legada.
- `ExecuteTrap` salva/restaura o `PPCContext` completo em torno da chamada. `ExecuteInterrupt` altera temporariamente TLS e usa o mesmo caminho de execução. Qualquer novo loop/frame precisa preservar esses contratos e a semântica de callback/reentrada.
- O dispatcher usa `ThreadState::Bind` para callbacks entre módulos; o estado ativo da thread e a restauração do binding precisam ser mantidos quando o novo executor chamar código host ou reentrar no runtime.

**Consequência para a migração:**
- Não substituir nem redefinir `PPCFunc` nesta fase.
- Introduzir uma segunda família de símbolos/tipos para blocos PPC e manter `PPCFunc` como fronteira de compatibilidade.
- O novo executor deve ser capaz de chamar uma função legada/import como operação host/guest externa e retomar o PC/continuação do bloco chamador, sem exigir que imports sejam convertidos em blocos.
- A tabela de registro deve distinguir explicitamente função legada e bloco novo, ou manter tabelas separadas; não armazenar ponteiros de tipos diferentes no mapa `PPCFunc*` nem fazer cast de função.
- A transição de um módulo para o novo formato precisa ser versionada/identificada para que o runtime saiba se a entrada registrada é uma função legada ou um bloco executável.
- Callbacks/reentrada são um requisito de aceitação: uma chamada host que reentre em função recompilada deve criar/retomar o estado de execução correto, sem perder o frame guest suspenso.
- `setjmp/longjmp`, SEH, traps e interrupções permanecem fora da primeira migração, mas a interface nova não pode invalidar seus caminhos legados.

**Decisão:** a proposta de interface por blocos permanece viável apenas como protocolo paralelo e incremental. A compatibilidade da ABI exige registro e despacho tipados separados, além de um adaptador explícito para imports/callbacks. Não é seguro começar alterando `PPCFunc` ou reutilizando `SetFunction` com casts.

Nenhum arquivo do SDK foi alterado e nenhum teste/CI/build Android/APK foi executado. Nenhuma mudança na branch de Save Game/cheats.


### Registro tipado e adaptador de imports/callbacks — 2026-12-11

SDK revalidado em `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Arquivos inspecionados nesta etapa:
- `include/rex/system/thread_state.h`
- `src/system/thread_state.cpp`
- `include/rex/system/function_dispatcher.h`
- `src/system/function_dispatcher.cpp`
- `include/rex/ppc/func.h`
- `include/rex/system/export_resolver.h`
- `src/system/export_resolver.cpp`
- `resources/templates/codegen/register_cpp.inja`
- `src/codegen/codegen_writer.cpp`
- `src/codegen/builders/control_flow.cpp`

**Novas confirmações do código:**
- `ThreadState` possui um único `PPCContext context_storage_`; `context()` retorna sempre esse contexto.
- `ThreadState::Bind` apenas define o ponteiro `thread_local ThreadState*`. Não existe pilha de frames, contexto ativo por frame ou mecanismo de continuação.
- `FunctionDispatcher::Execute` troca o binding para a thread recebida, altera temporariamente stack/LR e chama um `PPCFunc`. Não cria nem salva automaticamente um frame PPC completo.
- `ExecuteTrap` é um caminho específico que copia/restaura o `PPCContext` inteiro; não é um mecanismo geral de chamada aninhada.
- `RegisterModule` grava os endereços recebidos via `IModuleRegistrar::SetFunction` em uma única lista de endereços legados. `UnregisterModule` remove essas entradas e limpa a tabela de memória.
- O template `register_cpp.inja` registra todas as entradas com `SetFunction(address, PPCFunc)`; `PPCImageInfo` é exposto pelo módulo DLL, mas a compatibilidade do loader para uma segunda entrada de registro ainda precisa ser auditada.
- `ExportResolver` armazena metadados de exports e variáveis; não resolve ponteiros de bloco nem implementa chamadas/retornos PPC.

**Desenho recomendado — protocolo paralelo v1 (ainda não implementado):**

1. **Tipos sem mistura de ABI**
   - Manter `PPCFunc` e `IModuleRegistrar::SetFunction` exatamente como estão para módulos atuais, imports, thunks e callbacks legados.
   - Introduzir um tipo próprio, por exemplo `PPCBlockFunc`, com assinatura que receba um frame/estado de execução e devolva um resultado tipado.
   - Não converter ponteiros de função entre `PPCFunc*` e `PPCBlockFunc*`, nem armazenar ambos no mesmo mapa tipado.

2. **Registro separado e limpeza simétrica**
   - Adicionar uma interface distinta, conceitualmente `IBlockModuleRegistrar::SetBlockFunction(guest_pc, PPCBlockFunc*)`, e um mapa `guest_pc -> PPCBlockFunc*` independente.
   - Manter registros de endereços de blocos separados dos endereços legados dentro do controle de ciclo de vida do módulo; `UnregisterModule` deve remover ambos, mas sem apagar entradas do outro namespace por colisão de endereço.
   - Validar PC contra a faixa executável do módulo e rejeitar duplicatas/conflitos explicitamente.
   - O codegen deve gerar uma lista de blocos com endereço inicial exato e um registro tipado separado. Nunca registrar um endereço interior sem corpo de bloco gerado para aquele PC.

3. **Identificação/versionamento de módulo**
   - Preservar o símbolo/entrypoint atual `ReXModule_Register(IModuleRegistrar*)` para módulos legados.
   - A migração deve usar um contrato novo e explícito, por exemplo um entrypoint versionado de registro de blocos, acompanhado de versão de ABI e metadados de imagem.
   - O loader deve detectar o contrato novo e só então invocar o registro de blocos; ausência do símbolo/versão significa módulo legado.
   - Não presumir que o loader já suporta descoberta de símbolo opcional: localizar e auditar o carregador de DLL/módulos e a estrutura `PPCImageInfo` antes de implementar esse handshake.

4. **Frames por thread e reentrada**
   - Introduzir um frame de execução explícito, contendo pelo menos PC guest, contexto arquitetural PPC, estado de retorno/continuação e identidade do módulo/unidade.
   - A pilha de frames deve pertencer ao `ThreadState` (ou a um objeto de execução inequivocamente associado a ele), e não a uma variável TLS global independente. TLS continua identificando a thread ativa.
   - O executor deve empilhar um frame ao iniciar uma chamada guest e restaurar o frame anterior no retorno. Uma chamada host/import suspende o frame chamador, executa a ABI legada através de um adaptador e retoma a continuação.
   - Para preservar a ABI existente, o adaptador deve apresentar ao `PPCFunc` o `PPCContext&` esperado, copiar/materializar o estado do frame no contexto de chamada e reconciliar os registradores modificados ao retornar. A forma exata de fazer isso precisa respeitar o uso de `ThreadState::context()` por exports/callbacks; não se deve assumir que uma cópia isolada já basta.
   - Se o host reentrar no dispatcher, a nova execução deve empilhar outro frame/contexto, e o retorno deve restaurar o frame PPC suspenso. Testar chamadas aninhadas e callbacks entre módulos antes de habilitar o caminho novo.
   - Preservar binding anterior de `ThreadState` em todos os caminhos de saída, inclusive falha/trap; usar guarda RAII para evitar TLS preso em thread errada.

5. **Semântica do adaptador**
   - `CallHost` deve identificar se o destino é uma função legada registrada ou import e invocá-lo pela ABI `PPCFunc`; após retorno, o executor retoma em `return_pc`.
   - `CallGuest` cria frame guest; `ReturnGuest` consome frame e restaura o PC de continuação.
   - `TailTransfer` altera PC no frame atual sem empilhar novo frame.
   - `Trap` deve registrar PC e motivo; endereço ausente nunca deve ser reinterpretado como função legada por cast ou lookup aproximado.
   - Chamadas indiretas existentes permanecem no caminho legado até que haja uma decisão explícita para despacho tipado por endereço.

**Ordem segura de implementação após esta revisão:**
1. Auditar loader de módulos/DLL, `PPCImageInfo`, `REX_CALL_INDIRECT_FUNC`, thunks e todos os usos de `ThreadState::context()` em exports/callbacks.
2. Especificar a estrutura de frame e o adaptador host em teste isolado, incluindo reentrada aninhada e restauração de contexto/TLS.
3. Adicionar interfaces e mapas tipados separados, com registro/desregistro simétricos; manter módulos antigos inalterados.
4. Fazer codegen gerar e registrar blocos somente após a interface do runtime estar testada.
5. Migrar inicialmente `b`, `bc`, `bl` e `blr`; só depois tratar jump tables, SEH e `setjmp/longjmp`.

**Critérios novos de aceitação:**
- Um módulo legado continua registrando e executando exatamente pelo caminho `PPCFunc`.
- Um módulo v1 registra blocos sem casts e o desregistro remove todas as entradas dos dois registros.
- Uma chamada de bloco para import legado altera registradores conforme a ABI e retoma no PC correto.
- Callback host reentra em bloco guest, termina e restaura o frame/contexto suspenso.
- Duas reentradas aninhadas não sobrescrevem PC, LR, stack, contexto ou binding TLS do chamador.
- Falha/trap durante a chamada restaura o binding e não deixa frame órfão.
- Ciclos de blocos continuam sem recursão C++.

**Decisão desta etapa:** a separação em duas tabelas tipadas é necessária, mas o handshake de versão ainda depende da auditoria do loader. O principal bloqueio técnico para callbacks é que `ThreadState` atualmente não tem stack de frames e `context()` aponta para um único contexto fixo. Portanto, não iniciar patch no dispatcher/codegen até definir e testar o ownership do contexto por frame e o comportamento de `ThreadState::context()` durante reentrada.

Nenhum código de produção/teste foi alterado; nenhum teste/CI/build Android/APK foi executado. `context_backed_registers` permanece desativado globalmente. Save Game/cheats permanece intocado.


### Auditoria do loader, PPCImageInfo e thunks — 2026-12-11

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD consultado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Arquivos consultados:
- `include/rex/system/module.h`, `src/system/module.cpp`
- `include/rex/system/user_module.h`, `src/system/user_module.cpp`
- `include/rex/system/xmodule.h`, `src/system/xmodule.cpp`
- `include/rex/system/xex_module.h`
- `include/rex/system/kernel_module.h`, `src/system/kernel_module.cpp`
- `src/system/runtime.cpp`, `include/rex/runtime.h`
- `include/rex/system/xthread.h`
- `include/rex/ppc/context.h`

**Resultados confirmados:**
- O carregador de módulos de jogo é `UserModule`: detecta XEX/ELF, instancia `XexModule`/ `ElfModule`, carrega imagem e chama `OnLoad()`. `XModule::OnLoad` apenas registra o módulo no `KernelState`; não carrega uma DLL host nem procura `ReXModule_Register`.
- O símbolo gerado `ReXModule_Register(IModuleRegistrar*)` é contrato de registro de código gerado em módulo host/DLL, não o mecanismo de importação XEX do jogo. Não se deve presumir que o loader XEX atual descubra esse símbolo.
- O setup da imagem recompilada ocorre por `Runtime::Setup(const PPCImageInfo&, RuntimeConfig)`: inicializa uma única function table de entrypoint e percorre `image_info.func_mappings`, registrando cada `PPCFunc*` por `SetFunction`. O trecho consultado não contém handshake de versão nem tabela tipada alternativa.
- `PPCImageInfo` é consumido por esse caminho de inicialização do executável recompilado. A definição exata da estrutura ainda deve ser localizada no header que a declara antes de alterar seu layout/ABI.
- `KernelModule::GetProcAddressByOrdinal` encontra implementação nativa via `FindPPCFuncByName("__imp__...")`, aloca thunk com `AllocateThunk(PPCFunc*, caller_address)` e guarda cache por módulo chamador/ordinal.
- `UserModule::GetProcAddressByOrdinal` também pode alocar thunk para função XEX já registrada. Logo, o mecanismo de thunk atual é explicitamente tipado em `PPCFunc*`; blocos PPC não podem entrar nele sem uma camada de adaptação própria.
- `Module` oferece introspecção de seções/símbolos e verificação de seção executável, mas não contém interface de registro de código host.
- `XThread` contém estado de thread/fibra Xbox e inclui `ThreadState`; a auditoria estrutural aqui não provou que seja seguro colocar o frame PPC novo diretamente no objeto `XThread`. O ownership deve permanecer em `ThreadState`/executor até revisar ciclo de vida e fibras.
- O trecho de `PPCContext` mantém o estado arquitetural, mas a revisão anterior confirmou que `ThreadState` possui apenas um `context_storage_` fixo.

**Ajuste importante no desenho:**
- Não implementar versionamento procurando `ReXModule_Register` no carregador XEX. Esse símbolo pertence ao registro host de módulos gerados; o executável recompilado principal é inicializado via `PPCImageInfo`.
- A primeira integração deve provavelmente estender o contrato de imagem recompilada (`PPCImageInfo` ou uma estrutura v2 paralela) para fornecer mapa de blocos, mantendo o caminho `func_mappings` legado. Antes disso, localizar todos os produtores/consumidores de `PPCImageInfo`, o header da definição e a inicialização do projeto Android.
- Para DLLs host geradas, manter o entrypoint legado e planejar um segundo símbolo versionado apenas se/onde houver loader host real que o consuma; não confundir esse fluxo com XEX imports.
- Thunks de imports permanecem `PPCFunc`; para o primeiro protocolo de blocos, o adaptador deve ser invocado pelo executor de blocos e executar a função host sem alterar o tipo de thunk existente.

**Próxima etapa objetiva:** localizar a definição e todos os usos de `PPCImageInfo`, `PPCFuncMappings`, `REX_LOOKUP_FUNC`, `AllocateThunk` e `ThreadState::context()`; então fechar a proposta v2 da imagem recompilada e a semântica de cópia/reconciliação de contexto em chamada host. Nenhuma alteração de código ainda.

Nenhum código de produção/teste foi alterado; nenhum teste/CI/build Android/APK foi executado. `context_backed_registers` permanece desativado globalmente. Save Game/cheats permanece intocado.


### Definição e produtores de PPCImageInfo — 2026-12-12

SDK consultada: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD reconfirmado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

**Correção da anotação anterior:** a definição de `PPCImageInfo` foi localizada em `include/rex/image_info.h`; portanto, não está pendente localizar o header. A estrutura atual contém `code_base`, `code_size`, `image_base`, `image_size`, ponteiro `func_mappings`, flags `rexcrt_heap`, `register_modules` e `codegen_flags`. Não possui versão/size de ABI nem mapa de blocos.

Arquivos e responsabilidades confirmados:
- `include/rex/image_info.h`: definição da estrutura `PPCImageInfo`.
- `include/rex/ppc/func.h`: `PPCFuncMapping { size_t guest; PPCFunc* host; }`; `PPCFunc` permanece `void(PPCContext&, uint8_t*)`.
- `resources/templates/codegen/init_cpp.inja`: produtor gerado de `PPCImageConfig` e `PPCFuncMappings[]`, terminada por `{0, nullptr}`; a lista inclui funções elegíveis e imports.
- `resources/templates/codegen/register_cpp.inja`: produtor do registro host `ReXModule_Register(IModuleRegistrar*)` para DLLs e `ReXModule_GetImageInfo()` que retorna `PPCImageConfig`. O template explicita que layout da imagem deve corresponder às constantes usadas pelo macro `REX_LOOKUP_FUNC`.
- `src/codegen/codegen_writer.cpp`: coordena geração do arquivo `*_init.cpp` que contém configuração da imagem e tabela de funções.
- `src/system/runtime.cpp`: consumidor de `PPCImageInfo`; inicializa a tabela de funções e percorre `func_mappings`, registrando entradas por `SetFunction`. Rejeições de endereço provocam falha no setup.
- `include/rex/runtime.h`: expõe `Runtime::Setup(const PPCImageInfo&, RuntimeConfig)`.

**Estado de contexto confirmado diretamente:**
- `include/rex/system/thread_state.h`: `ThreadState::context()` retorna um único ponteiro `context_`, apontado para `context_storage_` alinhado a 64 bytes.
- `src/system/thread_state.cpp`: `Bind` apenas troca o ponteiro TLS `thread_state_`; não empilha contextos.
- `src/system/function_dispatcher.cpp`: execução legada obtém `thread_state->context()`, vincula a thread, ajusta temporariamente stack/LR, chama `PPCFunc` e restaura o binding após a chamada normal. `ExecuteTrap` copia/restaura o contexto completo especificamente para traps; isso não constitui uma pilha geral de frames.
- `include/rex/system/function_dispatcher.h`: registrar, procurar e alocar thunk são APIs tipadas em `PPCFunc*`; `AllocateThunk(PPCFunc*, caller_address)` não pode receber ponteiro de bloco por cast.

**Consequência para a proposta v2:**
1. Manter `PPCImageInfo` e `func_mappings` compatíveis com o consumidor atual; avaliar uma estrutura paralela `PPCImageInfoV2` ou extensão explicitamente versionada, sem alterar silenciosamente o layout usado por binários já gerados.
2. O contrato novo deve fornecer mapa de blocos tipado independente de `PPCFuncMapping`; não reutilizar `func_mappings`, `SetFunction` ou thunks legados para ponteiros de bloco.
3. O codegen gera `PPCImageConfig` e `PPCFuncMappings`; o caminho de blocos ainda não existe. A integração precisa atualizar produtor e consumidor em conjunto.
4. Antes de implementar, especificar como o frame PPC será materializado no `PPCContext` legado durante import/host call, como os registradores modificados serão reconciliados e como chamadas host que reentram no guest preservam/restauram contexto e TLS.
5. A auditoria global de todos os usos de `REX_LOOKUP_FUNC`, `AllocateThunk` e `ThreadState::context()` ainda não está concluída; a busca de código do GitHub não retornou resultados utilizáveis. Não declarar esses inventários completos.

**Próximo passo:** rastrear o macro `REX_LOOKUP_FUNC` e seus consumidores no runtime/Android, além de chamadas a `ThreadState::context()` em exports, imports, áudio, gráficos e callbacks; então desenhar e testar isoladamente o adaptador host/reentrada antes de qualquer alteração de ABI.

Nenhum código de produção/teste foi alterado; nenhum teste/CI/build Android/APK foi executado. `context_backed_registers` permanece desativado globalmente. Save Game/cheats permanece intocado.


### Auditoria de REX_LOOKUP_FUNC, chamadas indiretas e contextos de thread — 2026-12-12

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

**Resultados confirmados por inspeção dos arquivos:**

- `resources/templates/codegen/_indirect_call.inja` define `REX_LOOKUP_FUNC` como leitura direta de um slot tipado `PPCFunc**` na tabela por módulo, calculado a partir de `REX_IMAGE_BASE + REX_IMAGE_SIZE` e do deslocamento do endereço guest.
- `REX_CALL_INDIRECT_FUNC` valida o intervalo do módulo, tenta a tabela local e, se o slot não estiver registrado, chama `rex::runtime::ResolveIndirectFunction(target)`. O resultado continua sendo `PPCFunc*` e é invocado diretamente como `func(ctx, base)`. Portanto, a dispatch indireta atual não reconhece unidades PPCBlock nem pode ser reutilizada por cast.
- `src/system/kernel_module.cpp` e `src/system/user_module.cpp` usam `AllocateThunk(PPCFunc*, caller_address)`; thunks de imports/exports permanecem na ABI legada.
- `src/kernel/xboxkrnl/xboxkrnl_modules.cpp` obtém `caller_address` de `XThread::thread_state()->context()->lr` ao resolver `XexGetProcedureAddress`.
- `include/rex/ppc/function.h`, wrapper `GuestToHostFunction`, pega `ThreadState::Get()->context()`, cria um `PPCContext newCtx{}`, copia explicitamente apenas `r1`, `r13` e `fpscr`, traduz argumentos e executa a função PPC no contexto temporário. Isso é uma ponte host→guest específica, não uma cópia completa nem um adaptador geral de retorno/reentrada.
- `src/system/xthread.cpp` usa o contexto fixo em inicialização de thread, stash do PCR, spinlocks, entrega de APCs e serialização/restauração. Em `EnqueueApc`, há escolha explícita do contexto do chamador via `current_ppc_context()` quando existe thread TLS vinculada; não se deve trocar indiscriminadamente `context()` por contexto de frame.
- `src/system/kernel_state.cpp` usa o contexto da thread atual em `BeginDPCImpersonation` e `EndDPCImpersonation` para obter PCR/IRQL.
- A busca encontrou usos adicionais no runtime e subsistemas, mas não prova um inventário exaustivo de todo o repositório; `REX_LOOKUP_FUNC` é também expandido em código gerado e seu comportamento precisa ser preservado no modo legado.

**Implicações para o protocolo de blocos:**
1. Manter o caminho de indireção legado `PPCFunc*` e a tabela rápida de slots sem alterações para binários atuais.
2. Criar mapa/tabela de blocos separado, com tipo próprio e lookup exato por PC guest. O caminho de bloco não pode usar `REX_LOOKUP_FUNC` atual nem `ResolveIndirectFunction` sem uma nova API tipada.
3. Um frame PPC novo precisa coexistir com o `PPCContext` estável que o kernel, PCR, APC/DPC, exports e wrappers host consultam. Definir uma política explícita: contexto ativo do frame durante execução guest, exposição/restauração correta durante callback e contexto persistente da thread fora de execução.
4. `GuestToHostFunction` não é modelo suficiente para adaptação host→bloco: copia apenas parte do contexto e não reconcilia de forma geral os registradores alterados.
5. Thunks continuam sendo `PPCFunc*`; uma chamada de bloco para import deve suspender o frame, invocar o thunk legado com contexto ABI compatível e retomar no PC de continuação.
6. Reentrada via exports/callbacks precisa ser testada com `ThreadState::context()`, `current_ppc_context()`, LR, stack e binding TLS; a auditoria identificou consumidores reais que tornam perigosa uma troca simples de ponteiro.

**Próximo passo:** definir um contrato de contexto ativo que preserve os consumidores legados (incluindo callbacks APC/DPC e wrappers host), escrever testes isolados para chamada bloco→import→callback→bloco e somente então iniciar a implementação do executor. Não alterar `PPCFunc`, `REX_LOOKUP_FUNC` legado nem thunks nesta fase.

Nenhum código de produção/teste foi alterado; nenhum teste/CI/build Android/APK foi executado. `context_backed_registers` permanece desativado globalmente. Save Game/cheats permanece intocado.

## Auditoria do contexto PPC ativo e TLS — 2026-12-12

SDK auditada: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD confirmado `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Arquivos consultados:
- `include/rex/system/thread_state.h`
- `src/system/thread_state.cpp`
- `src/system/xthread.cpp`
- `include/rex/ppc/function.h`

Constatações verificadas:
- `ThreadState::context()` retorna `context_`, cujo valor inicial aponta para `context_storage_`; existe um único `PPCContext` persistente por `ThreadState`.
- `ThreadState::Bind` apenas altera o ponteiro `thread_local ThreadState* thread_state_`. Não há override de contexto, pilha TLS de contextos nem RAII para contextos PPC.
- `current_ppc_context()` é inline e retorna exatamente `ThreadState::Get()->context()`; não é um mecanismo independente de contexto ativo.
- `XThread::EnqueueApc` usa intencionalmente o contexto do chamador quando há ThreadState vinculada, inclusive ao enfileirar APC para outra thread. Essa semântica precisa ser preservada.
- O contexto persistente também é usado para inicialização/estado de thread, ponteiro `pcr->host_stash`, spinlocks/APC, passagem de argumentos em `XThread::Execute`, entrega/rundown de APCs e Save/Restore de thread.
- `GuestToHostFunction` lê `ts->context()`, cria `PPCContext newCtx{}` e copia apenas `r1`, `r13` e `fpscr` antes de traduzir argumentos e chamar a função. Não é uma ponte genérica capaz de preservar/reconciliar o estado arquitetural completo.
- O worker de XThread faz `ThreadState::Bind` ao iniciar; não foi encontrado mecanismo de restauração RAII do binding nesta auditoria.

Decisão técnica:
- Não mudar agora o significado de `ThreadState::context()` nem de `current_ppc_context()`: os usos de kernel/estado persistente dependem do contexto estável.
- A proposta de executor deve manter contexto-base explícito e frames PPC separados, com acesso explícito ao frame guest ativo apenas nos caminhos de execução que realmente precisam dele.
- Callbacks/reentrada precisam empilhar e restaurar frames por RAII sem sobrescrever o contexto-base; chamadas host/import devem receber um contexto ABI definido e reconciliar estado de forma explícita.
- Antes de implementar, especificar como APC/DPC, exports/wrappers host e `GuestToHostFunction` selecionam contexto-base versus frame ativo. Testar bloco→import→callback→bloco, restauração de frame/TLS após retorno e trap, e preservação do contexto-base.
- A busca global da API de code search não retornou resultados utilizáveis; portanto, o inventário acima é baseado nos pontos de uso efetivamente inspecionados, não uma prova de exaustividade.

Nenhum código de produção ou teste foi alterado. Nenhum CI/build Android/APK foi executado. `context_backed_registers` permanece desativado. Save Game/cheats permanece intocado.

## Contrato proposto para contexto ativo, imports e callbacks — 2026-12-12

Auditoria adicional da SDK `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Arquivos/pontos verificados:
- `src/system/function_dispatcher.cpp`: `Execute(ThreadState*, address)` obtém `thread_state->context()`, vincula TLS, ajusta stack/LR e chama `PPCFunc`; restaura stack/LR/TLS no caminho normal, mas a restauração não está protegida por RAII contra exceção.
- `ExecuteTrap` copia o contexto-base inteiro, executa, restaura a cópia e restaura bits guest do FPSCR.
- `ExecuteInterrupt` altera TLS do PCR antes da execução e restaura depois; a restauração também não está em escopo RAII no caminho de falha/saída antecipada.
- `KernelState::BeginDPCImpersonation/EndDPCImpersonation` consultam explicitamente `thread_state()->context()`.
- `XThread::DeliverAPCs` usa o contexto da thread para locks e chama rotinas por `ExecuteTrap`.
- `XThread::EnqueueApc` seleciona `current_ppc_context()` se há ThreadState vinculada, documentando que deve usar o contexto do chamador ao enfileirar APC para outra thread.
- `GuestToHostFunction` cria contexto temporário, copia apenas r1/r13/FPSCR e copia FPSCR de volta; não transfere estado PPC completo.
- `PPCContext` contém estado arquitetural (GPR, FPR, VMX, CR, CTR, XER, LR, FPSCR, VSCR SAT, MSR e alvo indireto), mas não contém PC guest ou estado de continuação.

Contrato mínimo recomendado (proposta, ainda não implementada):
1. Preservar sem alteração semântica `ThreadState::context()` e `current_ppc_context()` como acesso ao contexto-base legado até migração explícita e testada dos consumidores.
2. Adicionar uma API distinta para contexto de execução ativo, por exemplo `active_ppc_context()`, que retorne o contexto do frame guest no topo da pilha de execução da thread; fora de execução PPC retorna null ou sinaliza ausência de frame.
3. Armazenar a pilha de frames no estado de execução associado à thread, com escopo RAII. Não reutilizar `ThreadState::Bind` como pilha de frames: ele seleciona a thread TLS, não o contexto PPC.
4. Cada frame mantém seu próprio `PPCContext`, PC guest, estado de retorno e relação com o frame chamador. Chamadas guest criam/ativam frame filho; retorno restaura o frame pai; tail transfer altera PC no mesmo frame.
5. Uma chamada de bloco para import/host deve suspender logicamente o frame corrente, invocar a função host com a referência explícita ao `PPCContext` daquele frame e retomar o PC de continuação. Não chamar `FunctionDispatcher::Execute(ThreadState*, ...)` para isso se esse método sempre redirecionar ao contexto-base.
6. Manter imports/thunks `PPCFunc*` compatíveis: criar um adaptador explícito que invoque `PPCFunc(frame.context, base)` sob o binding de ThreadState correto, sem cast entre ponteiros de função. Callbacks guest reentrantes criam frame novo e ao retornar restauram o frame suspenso.
7. Acessos de kernel que representam estado da thread (PCR stash, Save/Restore, bookkeeping de thread, locks/APC/DPC que intencionalmente usam contexto-base) continuam usando API base explícita. A semântica de `EnqueueApc` deve ser preservada: APC para outra thread usa o frame do chamador quando chamado durante execução guest; fora dela usa contexto-base do alvo.
8. Auditar e migrar `GuestToHostFunction` separadamente: wrapper deve receber/selecionar explicitamente o contexto fonte, e sua cópia parcial não pode ser tratada como preservação completa de estado. Definir quais registradores/retornos são ABI-live antes de copiar de volta.

Sequência de testes obrigatória antes de integrar:
- Frame A → import legado PPCFunc → retorno ao PC de continuação de A com registradores preservados conforme ABI.
- Frame A → import → callback guest/frame B → retorno ao import → retorno a A, provando que A continua ativo e não há crescimento recursivo não limitado em tail transfers.
- `active_ppc_context()` aponta para o frame do topo e volta ao pai após retorno; `ThreadState::context()` permanece no contexto-base.
- `EnqueueApc` durante frame ativo usa o contexto do chamador; fora do frame ativo mantém fallback documentado.
- Trap/exceção durante import/callback restaura frame ativo e binding TLS.
- `ExecuteTrap`, `ExecuteInterrupt`, APC/DPC, Save/Restore e `GuestToHostFunction` mantêm comportamento legado nos testes existentes.

Riscos ainda abertos:
- Definir regra de propriedade/vida útil da pilha de frames e sincronização com reentrada na mesma thread.
- Definir estado arquitetural caller-saved/callee-saved para imports e callbacks; não copiar contexto inteiro sem contrato ABI.
- Corrigir restauração por RAII em dispatchers legados é uma alteração separada e deve ter testes de exceção/trap.
- `GuestToHostFunction` pode precisar de overload/contexto explícito; não alterar automaticamente todos os callers.
- `ExecuteInterrupt` e DPC/APC não devem ser redirecionados ao frame ativo sem decisão de semântica específica.

Nenhum código de produção/teste foi alterado nesta etapa. Nenhum CI/build Android/APK foi executado. `context_backed_registers` permanece desativado. Save Game/cheats permanece intocado.

## Primeira infraestrutura de frames PPC — 2026-12-12

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, base auditada `75ddfa3d6a1704cb1a3b698525e84db193c4d1c2`.

Alterações realizadas:
- `include/rex/system/thread_state.h`: adicionados `PPCExecutionFrame` (contexto PPC próprio + `guest_pc`), pilha de frames por `ThreadState`, acesso `active_frame()`/`active_context()`, escopo RAII `PPCExecutionFrameScope` e helper TLS `active_ppc_context()`.
- `src/system/thread_state.cpp`: push/pop LIFO, construção/destruição do escopo RAII e assert de que não se destrói ThreadState com frames ativos.
- `tests/unit/system/function_dispatcher_test.cpp`: teste de escopos aninhados que verifica frame callback ativo, restauração do frame pai, retorno a ausência de frame e preservação do contexto-base legado.

Commits na branch SDK:
- Header: `698fbec01c4a2a6dc06a0698d2759d112d377c23`
- Implementação: `14f7131addef30b33ece4952ea345081f49da86f`
- Teste: `94a4f77921ce6b1fcefbd8173d09b5e711049604`

Limites desta etapa:
- A pilha é infraestrutura isolada; ainda não está conectada ao codegen, ao dispatcher de blocos, a imports ou a callbacks guest.
- `ThreadState::context()` e `current_ppc_context()` permanecem inalterados.
- O teste foi adicionado, mas não executado; não há confirmação de compilação/CI.
- Nenhum APK foi gerado.
- Não houve alteração em `PPCFunc`, `REX_LOOKUP_FUNC`, thunks, `context_backed_registers), nem no trabalho separado de Save Game/cheats.

Próximo passo: executar CI/testes da SDK para validar a infraestrutura e corrigir qualquer falha antes de conectá-la ao executor de blocos. Em seguida, implementar adaptador tipado de chamada host/import que recebe explicitamente o contexto do frame, com teste de retorno à continuação; não redirecionar o dispatcher legado ao frame ativo sem contrato específico.

Ajuste de teste após revisão: o teste de `active_ppc_context()` agora vincula explicitamente o `ThreadState` ao TLS durante a verificação e desfaz o binding ao final. Commit adicional na SDK: `85228c2476d8a8da917e3a8bb7185e54a9961244`. A alteração corrige a precondição do helper; os testes ainda não foram executados.

## Validação inicial da infraestrutura de frames — 2026-12-14

CI da SDK `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`:
- Commit `85228c2476d8a8da917e3a8bb7185e54a9961244`: workflow **PPC codegen unit tests #70** concluiu com sucesso. Os passos de build de `unit_tests`/`ppc_tests` e execução dos testes passaram.
- No mesmo commit, **Lint & Format Check #80** falhou somente por duas violações de clang-format: alinhamento da assinatura do construtor em `src/system/thread_state.cpp` e linha em branco extra antes do novo teste.
- Correções de formatação aplicadas em commits `f2915c844f420e5d9410243116ed52add09e9ca8` e `c41750004d3d9271a2bb85fda7522d163fe61871`.
- Novos workflows para o HEAD `c41750004d3d9271a2bb85fda7522d163fe61871`: **Lint & Format Check #81** e **PPC codegen unit tests #71** foram encontrados em execução na última consulta. Resultado final ainda pendente; não declarar validação completa até ambos concluírem.

A etapa confirma que a versão anterior compilou e passou os testes unitários existentes, mas o teste novo ainda precisa ser confirmado na execução do HEAD corrigido. Nenhum APK foi gerado.



## Estado consolidado para retomada — 2026-12-15

### Objetivo e situação do APK
- Objetivo permanece: recompilação estática/nativa de Resident Evil Code: Veronica X (Xbox 360) para Android ARM64 com ReXGlue/ReXRuntime; não é emulação.
- **Ainda não existe APK funcional confirmado nesta linha Project-VeronicaX.** O scaffold Android/launcher existe, mas isso não significa que o código do jogo esteja integrado.
- A pipeline de análise/codegen precisa completar a validação, gerar C++ do título, integrar o executor/runtime Android, compilar com NDK e só então empacotar/testar o APK no aparelho.
- Não prometer prazo nem declarar APK pronto sem artefato verificável e teste real.

### Repositórios e branches canônicos
- Projeto: `marcuscastrooutlok-web/Project-VeronicaX`, branch `android-arm64`; continuidade em `CONTINUATION.md`.
- SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.
- XEX privado: `marcuscastrooutlok-web/recvx-private-build`, branch `veronicax-game-input`, arquivo `game/Default.xex`.
- Não tocar no trabalho separado de Save Game/cheats, especialmente na branch `save-state-frame-prototype` do SDK.

### Arquitetura PPC já investigada
- A ABI legada `PPCFunc = void(PPCContext&, uint8_t* base)`, `SetFunction`, `REX_LOOKUP_FUNC`, imports e thunks permanece baseada em `PPCFunc*`; não converter ponteiros por cast nem reutilizar a tabela legada para funções de bloco.
- O codegen atual emite uma função C++ monolítica por `FunctionNode`; branches para endereços interiores de outras funções não são resolvidos genericamente. A simples emissão de labels não gera o corpo do bloco de destino.
- A direção arquitetural proposta é uma camada tipada separada de blocos PPC e dispatcher por PC guest, com resultados explícitos (continuar, chamada guest, retorno, tail transfer, chamada host/import, trap). Tail transfer deve reutilizar frame, evitando crescimento de stack nativa em loops.
- Preservar `ThreadState::context()` e `current_ppc_context()` como contexto-base legado até migração explícita. Kernel, PCR, APC/DPC, Save/Restore e wrappers dependem dessa semântica.
- Contexto de frame deve ser separado; chamadas bloco→import precisam de adaptador explícito para invocar o thunk `PPCFunc*` com contexto ABI definido e reconciliar estado. Callbacks guest reentrantes precisam suspender/retomar frames corretamente.
- `PPCImageInfo` atual não possui mapa de blocos nem versionamento ABI; não alterar seu layout silenciosamente. Planejar tabela/estrutura paralela versionada.
- `context_backed_registers` continua desativado globalmente.

### Infraestrutura de frames implementada na SDK
- Em `include/rex/system/thread_state.h`: `PPCExecutionFrame` com `PPCContext` e `guest_pc`; pilha por `ThreadState`; `active_frame()`, `active_context()`, `PPCExecutionFrameScope` RAII e helper TLS `active_ppc_context()`.
- Em `src/system/thread_state.cpp`: push/pop LIFO, escopo RAII e assert contra destruição com frames ativos.
- Teste em `tests/unit/system/function_dispatcher_test.cpp`: frames aninhados, callback, restauração do frame pai e preservação do contexto-base.
- Commits SDK: `698fbec01c4a2a6dc06a0698d2759d112d377c23`, `14f7131addef30b33ece4952ea345081f49da86f`, `94a4f77921ce6b1fcefbd8173d09b5e711049604`, `85228c2476d8a8da917e3a8bb7185e54a9961244`, `f2915c844f420e5d9410243116ed52add09e9ca8`, `c41750004d3d9271a2bb85fda7522d163fe61871`.
- Limite: infraestrutura ainda não está ligada ao codegen, executor, imports ou callbacks. Não equivale a execução do jogo.

### CI mais recente conhecido (não presumir estado atual)
- Commit `85228c2476d8a8da917e3a8bb7185e54a9961244`: **PPC codegen unit tests #70** passou; **Lint & Format Check #80** falhou por formatação.
- Correções de estilo foram enviadas nos commits `f2915c844f420e5d9410243116ed52add09e9ca8` e `c41750004d3d9271a2bb85fda7522d163fe61871`.
- Para HEAD `c41750004d3d9271a2bb85fda7522d163fe61871`: Lint #81 (run ID `49265761248`, job `151570929798`) foi consultado e falhou com uma violação restante em `tests/unit/system/function_dispatcher_test.cpp:280`; PPC codegen unit tests #71 (run ID `49265761143`, job `151570929264`) estava em andamento na última consulta.
- Portanto, **CI do HEAD corrigido não está validado**. É necessário buscar o arquivo atual, corrigir clang-format na linha indicada, disparar/verificar workflows e registrar resultados reais.

### Próximas ações concretas
1. Buscar a versão atual de `tests/unit/system/function_dispatcher_test.cpp` na branch SDK `test/ppc-interior-branch-targets`; corrigir exatamente a violação clang-format indicada na linha 280, sem alterações especulativas.
2. Consultar o resultado final do run #71; se falhou, obter log e corrigir a causa real.
3. Verificar CI do novo HEAD após a correção (lint e testes unitários); registrar commits, IDs e resultados.
4. Atualizar este arquivo com os resultados verificados.
5. Com a infraestrutura de frames validada, implementar primeiro o adaptador tipado de import/host com teste Frame A → PPCFunc import → retorno à continuação de A; depois callback reentrante Frame A → import → Frame B → retorno a A.
6. Só depois iniciar o dispatcher de blocos e integração com codegen, preservando o caminho PPCFunc legado.
7. Retomar a geração completa do código do jogo, integração NDK/runtime Android e APK somente após resolver as etapas anteriores.

### Regras para a próxima sessão
- Trabalhar em português, com instruções compatíveis com Android/Termux e GitHub Actions; o usuário não dispõe de computador.
- Ao receber “Ok”, executar a próxima ação concreta; evitar ciclos de investigação sem mudança verificável.
- Distinguir claramente: feito, falhou, em andamento e ainda não iniciado.
- Ao atualizar esta continuidade, informar sempre repositório, branch, caminho e SHA do commit.
- Não expor secrets/tokens. Não modificar o trabalho separado de Save Game/cheats.


## Rechecagem dos workflows da SDK — 2026-12-15

Branch SDK: `marcuscastrooutlok-web/rexglue-sdk/test/ppc-interior-branch-targets`, HEAD confirmado `c41750004d3d9271a2bb85fda7522d163fe61871`.

- **PPC codegen unit tests #71** — run `49265761143`, job `151570929264`: conclusão `success`. Configuração, build de `unit_tests`/ `ppc_tests` e execução dos testes passaram.
- **Lint & Format Check #81** — run `49265761248`, job `151570929798`: conclusão `failure`. Log aponta uma ocorrência de clang-format em `tests/unit/system/function_dispatcher_test.cpp:280:2`.
- O arquivo foi reaberto na branch e a linha 280 atual é o fechamento do teste anterior; a tentativa de aplicar uma substituição presumida foi abortada porque o conteúdo não correspondia ao padrão esperado. Nenhum arquivo da SDK foi alterado nesta sessão.
- Resultado: testes unitários do HEAD passam, mas a validação completa da SDK continua bloqueada pelo lint. Não marcar a infraestrutura de frames como totalmente validada.
- Próxima ação: obter o diff exato do clang-format 20.1.8 para essa linha (sem adivinhar a mudança), aplicar somente a formatação indicada, verificar novo CI e então seguir para o adaptador PPCFunc de import/host.


## Correção confirmada do lint e auditoria inicial do bridge — 2026-12-15

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `c41750004d3d9271a2bb85fda7522d163fe61871`.

### CI corrigido — esta seção substitui o status antigo de lint pendente
- O run **Lint & Format Check #81** (ID `49265761248`) foi executado no commit anterior `f2915c844f420e5d9410243116ed52add09e9ca8`, não no HEAD atual. A API do commit `c417500...` confirma que esse commit removeu exatamente uma linha em branco extra antes do teste de frames (diff `@@ -279,7 +279,6 @@`).
- No commit `c417500...`, **PPC codegen unit tests #72** (run `49265770163`) concluiu `success` e **Lint & Format Check #82** (run `49265770162`) concluiu `success`.
- Portanto, a infraestrutura atual de frames passou os dois workflows no HEAD `c417500...`; a falha #81 é histórica e foi corrigida. Nenhuma nova alteração de código foi necessária nesta rechecagem.

### Auditoria inicial para o adaptador import/host
Arquivos lidos diretamente no HEAD acima:
- `include/rex/system/thread_state.h`
- `src/system/thread_state.cpp`
- `include/rex/system/function_dispatcher.h`
- `src/system/function_dispatcher.cpp`

Constatações que devem orientar a implementação:
- `ThreadState::context()` continua retornando o contexto-base persistente; `active_ppc_context()` retorna o contexto do frame ativo, quando existe.
- O método privado `FunctionDispatcher::Execute(ThreadState*, uint32_t)` chama `GetFunction(address)` e executa `fn(*thread_state->context(), memory_->virtual_membase())`. Portanto, ele ainda não usa o frame ativo e não pode ser reutilizado diretamente como bridge para um frame PPC.
- A ABI importada permanece `PPCFunc(PPCContext&, uint8_t* base)`; o adaptador deve invocar o ponteiro tipado com a referência explícita ao contexto do frame, sem casts de ponteiro de função.
- O dispatcher legado ajusta stack/LR e binding TLS manualmente, restaurando no caminho normal. Não redirecionar globalmente esse caminho para `active_ppc_context()`; desenhar um entry point separado e com restauração RAII.
- `PPCExecutionFrameScope` já fornece push/pop LIFO, mas o frame é caller-owned e deve sobreviver ao escopo.

Estado desta etapa: nenhuma mudança de produção/teste foi feita após a auditoria; nenhum APK/build Android foi executado. Próxima ação técnica: especificar o contrato de chamada do adaptador (registradores/stack/PC de continuação e exceções), localizar testes e callers de imports/thunks, então implementar o teste Frame A → PPCFunc import → continuação A. Em seguida, cobrir callback reentrante Frame A → import → Frame B → retorno A. Preservar a semântica de contexto-base para kernel/APC/DPC/Save-Restore e não tocar em Save Game/cheats.


## Auditoria de chamadas import PPCFunc — 2026-12-15

SDK consultada: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`, HEAD `c41750004d3d9271a2bb85fda7522d163fe61871`.

Arquivos lidos diretamente:
- `include/rex/system/thread_state.h` (blob `937f0e62d5793618347b654a9aa7aeaf063e1eb8`)
- `src/system/thread_state.cpp` (blob `5898dae1a26d200eaafdbafa8e653570bfd49ecc`)
- `include/rex/ppc/function.h` (blob `611a52f41fe92b76759311e1f6af172ccf61cf2b`)
- `include/rex/system/function_dispatcher.h` (blob `916f3d6bfa4141cb950f9dbcf5c242ead7684419`)
- `src/system/function_dispatcher.cpp` (blob `bd4310951d479706603e033b208b4cd16b0a486c`)
- `tests/unit/system/function_dispatcher_test.cpp` (blob `3332b5391d6fd90051003b3b8cb9c5839874ff2c`)

### Contratos confirmados
- A ABI continua `PPCFunc = void(PPCContext&, uint8_t* base)`; a tabela do dispatcher armazena `PPCFunc*`.
- `FunctionDispatcher::Execute(ThreadState*, address)` resolve o ponteiro por endereço e invoca a função com `*thread_state->context()`, isto é, contexto-base. Não serve como caminho direto para execução de import no frame ativo.
- `ThreadState::active_context()`/ `active_ppc_context()` expõem o contexto do frame ativo, mas `current_ppc_context()` intencionalmente continua retornando o contexto-base.
- `PPCExecutionFrameScope` faz push/pop LIFO e requer que o frame seja caller-owned e sobreviva ao scope.
- `GuestToHostFunction` em `include/rex/ppc/function.h` obtém `ts->context()`, constrói contexto temporário e copia somente `r1`, `r13` e FPSCR antes da chamada; copia FPSCR de volta. Não é um bridge genérico de estado PPC nem pode ser assumido como preservador de todos os registradores.
- O dispatcher legado ajusta `r1`, LR e binding TLS manualmente, restaurando-os apenas no caminho normal. Um novo adaptador não deve depender desse caminho nem redirecionar globalmente a ABI antiga.

### Decisão para o primeiro adaptador (a implementar)
- Criar entry point explícito e separado para invocar um `PPCFunc*` importado com `PPCExecutionFrame::context` e o `virtual_membase()` do runtime.
- O adaptador deve ativar o frame por escopo RAII e restaurar o binding TLS anterior por RAII, sem alterar o significado de `ThreadState::context()`/ `current_ppc_context()`.
- A função importada recebe o contexto explicitamente por referência; não fazer cast de ponteiro de função.
- Não copiar contexto inteiro para/de temporário. O estado arquitetural permanece no frame; a política de caller/callee-saved e os efeitos colaterais de cada import devem ser testados e documentados.
- Primeiro teste: Frame A com PC/registradores sentinela → import PPCFunc verifica que recebeu o contexto A e que `active_ppc_context()` aponta para A, altera resultado em r3 → ao retornar, A continua ativo, PC de continuação permanece correto, contexto-base inalterado.
- Segundo teste: import do Frame A provoca callback reentrante que ativa Frame B; ao retornar, B sai do topo e A volta a ser o frame ativo, com seu PC/estado preservados.
- Incluir teste de restauração de TLS/frame no caminho de exceção/trap se o contrato do projeto permitir exceções; confirmar política de falhas fatais antes de codificar.

### Estado desta sessão
Nenhum arquivo de produção/teste da SDK foi alterado nesta etapa; nenhum novo workflow foi disparado. A auditoria identificou o contrato e os riscos, mas o adaptador ainda não foi implementado. Não há APK funcional confirmado. Próxima ação: implementar o entry point separado e os dois testes descritos, executar PPC unit tests e lint, e registrar os resultados reais. Não modificar `PPCFunc`, `REX_LOOKUP_FUNC`, thunks legados, contexto-base, nem o trabalho separado de Save Game/cheats.


## Primeiro adaptador PPCFunc por frame — 2026-12-15

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

### Alterações commitadas
- Header `include/rex/system/function_dispatcher.h`: declarou `FunctionDispatcher::ExecuteFrameFunction(ThreadState*, PPCExecutionFrame*, PPCFunc*, uint32_t continuation_pc)`.
- Source `src/system/function_dispatcher.cpp`: implementou caminho separado. Valida ponteiros, salva/restaura o ThreadState TLS anterior por RAII, define `frame->guest_pc = continuation_pc`, ativa o frame via `PPCExecutionFrameScope` e chama `func(frame->context, memory_->virtual_membase())`.
- Teste `tests/unit/system/function_dispatcher_test.cpp`: adicionou `FunctionDispatcher: frame import uses frame context and preserves base context`, verificando contexto recebido, `active_ppc_context()`, contexto-base via `current_ppc_context()`, r3, PC de continuação, pop do frame e restauração do TLS.

Commits da SDK (ordem):
- Header: `7b59ef69e36943c62d56a17d7fe9250e016eb371`
- Source: `0fc0cd2c8cfd56dd5d7891b119a0a274b67e06b0`
- Teste: `637a81757a4e680dd99f91e73c3810cb92b5d838` (HEAD confirmado via API de branch).

### Validação pendente / limitações
- Consulta dos workflows associados ao commit `637a817...` retornou lista vazia; ainda não há resultado CI associado a este HEAD. Não declarar build/teste como aprovado.
- Nenhum teste foi executado localmente nesta sessão.
- O primeiro teste cobre a chamada simples e a restauração do estado-base/TLS; a reentrada A → import → Frame B → retorno A ainda não foi implementada/testada.
- O adaptador recebe um ponteiro PPCFunc explicitamente; não faz lookup/registro automático de import, não altera a ABI legada e ainda não está integrado ao executor de blocos/codegen.
- Próximas ações: confirmar como disparar workflows neste branch (verificar triggers/PR), corrigir qualquer falha de compilação/clang-format; depois adicionar teste reentrante aninhado e teste de restauração de TLS/frame em falha compatível com a política de exceções do projeto. Só então ligar imports/thunks ao executor PPC por PC.

Nenhuma alteração foi feita no repositório Project-VeronicaX além deste registro; nenhum APK foi produzido.


## Validação do adaptador PPC por frame e reentrada — 2026-12-15

SDK: `marcuscastrooutlok-web/rexglue-sdk`, branch `test/ppc-interior-branch-targets`.

- O commit `637a81757a4e680dd99f91e73c3810cb92b5d838` teve o workflow **PPC codegen unit tests #75** concluído com sucesso (run `49679281463`). O build C++ e a execução do conjunto CTest passaram.
- O workflow **Lint & Format Check #85** falhou exclusivamente no passo de formatação, apontando linhas de quebra/indentação em `include/rex/system/function_dispatcher.h` e `src/system/function_dispatcher.cpp`. O log não apontou erro de script ou dependência; esses passos foram ignorados por causa da falha anterior.
- Foram enviados ajustes de formatação nos commits `98d3769e036cf3d11f1cfee6132a7ce1c0ccf315` (header) e `07b0413b51aa5f026b1cad75c2df4b25fc440218` (source).
- Foi adicionado teste de reentrada `FunctionDispatcher: reentrant frame import restores parent frame` no commit `6ec03fbaa9de2efd6f6baa50910c3ce22bfd278e`. Ele verifica ativação de Frame B dentro do import do Frame A, preservação dos PCs de continuação e retorno do Frame A como frame ativo após B.
- HEAD confirmado da branch: `6ec03fbaa9de2efd6f6baa50910c3ce22bfd278e`.
- Workflows para o HEAD mais recente: **Lint & Format Check #88** (run `49684622594`) e **PPC codegen unit tests #78** (run `49684622586`) foram iniciados e estavam em andamento na última consulta. Resultado ainda não confirmado.

### Estado técnico
- Adaptador separado `ExecuteFrameFunction` está implementado e o teste simples passou no CI #75.
- Teste reentrante foi adicionado, mas ainda aguarda resultado do CI #78.
- Não integrar ainda ao executor de blocos ou ao caminho legado antes da validação final.
- Próxima ação: consultar resultados finais dos runs #88 e #78; corrigir eventuais falhas; só depois avançar para integração de imports/dispatcher por PC. Não alterar a branch `save-state-frame-prototype`.
- Nenhum APK foi produzido nesta etapa.


## Ajuste adicional de clang-format — 2026-12-15

- O Lint #88 (run `49684622594`) falhou novamente no passo clang-format. Log detalhado apontou a definição de `ExecuteFrameFunction` em `src/system/function_dispatcher.cpp` e a chamada longa de `REQUIRE` em `tests/unit/system/function_dispatcher_test.cpp` (além do fechamento de arquivo na linha 371, que será reavaliado pelo próximo lint).
- Foram feitos ajustes adicionais nos commits SDK `a40729fde58f285a3b2d3e5c284358d2c1add77e` (source) e `87f7373a5abc705e85744d80baee0b9477e35394` (teste).
- Runs iniciados após esses ajustes: Lint #89 `49684770257` e Unit Tests #79 `49684770336`; ambos estavam em andamento na última consulta. Unit Tests #78 `49684622586` também permanecia em andamento para o commit anterior.
- Próxima ação obrigatória: verificar conclusão dos runs #89/#79. Não marcar lint como corrigido até obter conclusão verde. Se persistir a falha de formatação, obter log e aplicar o formato exato.
