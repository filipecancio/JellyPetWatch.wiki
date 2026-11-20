Bem-vindo à documentação técnica e matemática completa do JellyPetWatch, um Tamagotchi tátil, orgânico e interativo para Apple Watch (watchOS 10+).

Neste projeto, não existe nenhuma imagem PNG, sprite sheet ou modelo 3D importado para o bichinho. Cada curva gelatinosa, fusão líquida, refração de luz com dispersão cromática, reflexo especular e expressão facial kawaii é sintetizada matematicamente em tempo real na GPU a 60 FPS usando Signed Distance Fields (SDF), o operador Polynomial Smooth Minimum (smin) e física de Oscilador Harmônico Subamortecido (Mola 2D).

🏗️ 1. Arquitetura do Sistema e Pipeline de Dados

O projeto é dividido em camadas enxutas e desacopladas:

Arquivo | Camada | Papel Principal
-- | -- | --
JellyPetWatchApp.swift | App Lifecycle | Inicializa a cena WindowGroup do watchOS com JellyPetWatchScreen.
JellyPetState.swift | Domain & State | Modelo @Observable JellyPetState, temas cromáticos JellyEssence, partículas FloatingHeart e haptics do relógio.
JellyPetWatchScreen.swift | Presentation (HUD) | Interface SwiftUI para Apple Watch: pílula de humor/afeto no topo, botões de ação na base e vínculo com .digitalCrownRotation.
JellyPetMembraneView.swift | Physics & GPU Bridge | Une o DragGesture do SwiftUI à cena JellyPetShaderScene (SKScene), rodando o loop de física a 60 FPS e injetando 15 SKUniforms na GPU.
JellyPetSDFShader.swift | GPU Fragment Shader | O coração matemático em JellyPetSDFShader.fragmentSource: SDF, smin, refração cromática, Blinn-Phong, Fresnel e rosto kawaii.
JellyPetMembrane.metal | Metal Reference | Implementação de referência Metal (sdRoundBox, sdCircle, smin) mantendo paridade 1:1 com membrana-ios.

1.1 Por que SKShader no watchOS em vez de SwiftUI.Layer?

No iOS 17+, é comum usar modificadores SwiftUI .layerEffect(ShaderLibrary.default.meuShader(...)) com funções Metal marcadas como [[ stitchable ]]. Porém, no SDK do watchOS, o cabeçalho <SwiftUI/SwiftUI_Metal.h> desabilita SwiftUI::Layer com a diretiva #if !TARGET_OS_WATCH (como documentado em [JellyPetMembrane.metal](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Shaders/JellyPetMembrane.metal#L1-L11)).

Para garantir 60 FPS nativos na GPU Metal do Apple Watch:
1. Criamos a [JellyPetShaderScene](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Components/JellyPetMembraneView.swift#L7-L220) (SKScene) renderizada via SpriteView(scene: scene, preferredFramesPerSecond: 60).
2. Geramos uma textura de 1×1 pixel branco em memória ([pixelTexture](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Components/JellyPetMembraneView.swift#L8-L12)) e a esticamos em um SKSpriteNode (quadNode) que cobre toda a tela do relógio.
3. Anexamos um SKShader contendo [JellyPetSDFShader.fragmentSource](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Shaders/JellyPetSDFShader.swift#L12-L185) ao quadNode. O SpriteKit compila esse shader internamente para Metal nativo no watchOS e o executa para cada pixel da tela.

[!IMPORTANT]
Por que usamos u_anim_time em vez de u_time? No SKShader, o identificador u_time é reservado pelo SpriteKit. Por isso criamos o uniforme dedicado u_anim_time, alimentado diretamente pelo currentTime do método [update(_:)](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Components/JellyPetMembraneView.swift#L112-L219).

1.2 Diagrama de Arquitetura em Camadas

```mermaid
graph TD
    subgraph WatchOS_App["⌚ Camada SwiftUI (watchOS)"]
        App["JellyPetWatchApp\n(@main)"] --> Screen["JellyPetWatchScreen\n(ZStack + Digital Crown)"]
        Screen --> HUD_Top["topStatusPill\n(Humor + Barra de Afeto)"]
        Screen --> HUD_Bottom["bottomActionDock\n(Botão Snack + Botão Essência)"]
        Screen --> MembraneView["JellyPetMembraneView\n(GeometryReader + DragGesture + Corações)"]
    end

    subgraph State_Layer["🧠 Estado Reativo (@Observable)"]
        PetState["JellyPetState\n- affection: Double\n- essence: JellyEssence\n- crownTension: Double\n- pettingIntensity: Double\n- floatingHearts: [FloatingHeart]"]
        Essence["JellyEssence\n(Sakura, Cristal, Cósmico, Menta)\nbodyRGB / accentRGB"]
        PetState --> Essence
    end

    subgraph Physics_Scene["⚙️ Motor Físico 60 FPS (SpriteKit)"]
        SKScene["JellyPetShaderScene (SKScene)\n- Oscilador Harmônico 2D\n- Squash & Stretch\n- Animação de Snack\n- Gerador de Piscadas (Blink)"]
        Quad["quadNode (SKSpriteNode)\nTextura 1x1 esticada na tela"]
        SKScene --> Quad
    end

    subgraph GPU_Shader["🎨 Pipeline GPU (JellyPetSDFShader)"]
        Shader["Fragment Shader (60 FPS por Pixel)\n1. Avalia SDF + smin (3 amostras: p, p+dx, p+dy)\n2. Gradiente 2D e Normal 3D\n3. Fundo + Refração RGB\n4. Rosto Kawaii Procedural\n5. Blinn-Phong + Fresnel + AA"]
    end

    Screen <--> PetState
    MembraneView <--> PetState
    MembraneView --> SKScene
    Quad --> Shader
```

1.3 Fluxo de Atualização a 60 FPS (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 Usuário (Pulso)
    participant View as JellyPetMembraneView
    participant State as JellyPetState
    participant Scene as JellyPetShaderScene (CPU)
    participant GPU as JellyPetSDFShader (GPU)

    User->>View: Arrasta o dedo na tela (DragGesture.onChanged)
    View->>Scene: Define isDragging = true e targetTouchOffset
    View->>State: registerPetting(at: location)
    State->>State: Aumenta affection (+0.012), pettingIntensity = 1.0
    State->>User: Dispara Haptic (.click) + Cria FloatingHeart (a cada 180ms)

    loop A cada Frame (60 FPS / ~16.6ms)
        Scene->>Scene: Calcula dt e integra Mola 2D (currentTouchOffset, touchVelocity)
        Scene->>State: onTick(dt) -> decai afeto/carinho se solto
        Scene->>Scene: Calcula Respiração + Squash & Stretch (halfW, halfH)
        Scene->>Scene: Atualiza posição da Gota de Snack e Piscada (uBlink)
        Scene->>GPU: Envia 15 SKUniforms atualizados
        GPU->>GPU: Executa main() em paralelo para todos os pixels da tela
        GPU-->>User: Renderiza Gelatina Liquid Glass + Rosto Kawaii
    end

    User->>View: Solta o dedo (DragGesture.onEnded)
    View->>Scene: isDragging = false, targetTouchOffset = .zero
    View->>State: endPetting()
    Note over Scene,GPU: A mola subamortecida oscila ao redor do centro (efeito Jiggle!)
```

1.4 Máquina de Estados de Humor e Afeto
A propriedade [moodTitle](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Models/JellyPetState.swift#L97-L111) em [JellyPetState](file:///Users/cancio/.gemini/antigravity/scratch/JellyPetWatch/JellyPetWatch/Models/JellyPetState.swift#L72-L169) reflete o estado emocional do bichinho em tempo real:

```mermaid
stateDiagram-v2
    [*] --> Feliz : Início (affection = 0.72)

    state "Ronronando 🫧" as Ronronando
    state "Radiante 💖" as Radiante
    state "Feliz ✨" as Feliz
    state "Quer Carinho 🥺" as QuerCarinho
    state "Carente 💧" as Carente

    Feliz --> Ronronando : Toque / Snack (isBeingPetted ou intensity > 0.45)
    Radiante --> Ronronando : Toque / Snack
    QuerCarinho --> Ronronando : Toque / Snack
    Carente --> Ronronando : Toque / Snack

    Ronronando --> Radiante : Solta o dedo (affection >= 0.80)
    Ronronando --> Feliz : Solta o dedo (0.45 <= affection < 0.80)
    Ronronando --> QuerCarinho : Solta o dedo (0.20 <= affection < 0.45)

    Radiante --> Feliz : Decaimento temporal (-0.004/s)
    Feliz --> QuerCarinho : Decaimento temporal (-0.004/s)
    QuerCarinho --> Carente : Decaimento temporal (affection < 0.20, mín 0.10)
```