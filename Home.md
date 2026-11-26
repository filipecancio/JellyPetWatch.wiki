# 🫧 JellyPetWatch — Wiki Oficial & Guia Definitivo (Zero to Hero)

Bem-vindo à documentação técnica e matemática completa do **JellyPetWatch**, um Tamagotchi tátil, orgânico e interativo para **Apple Watch (watchOS 10+)**.

Neste projeto, **não existe nenhuma imagem PNG, sprite sheet ou modelo 3D importado** para o bichinho. Cada curva gelatinosa, fusão líquida, refração de luz com dispersão cromática, reflexo especular e expressão facial kawaii é **sintetizada matematicamente em tempo real na GPU a 60 FPS** usando **Signed Distance Fields (SDF)**, o operador **Polynomial Smooth Minimum (`smin`)** e física de **Oscilador Harmônico Subamortecido (Mola 2D)**.

---

## 🧭 Mapa de Navegação da Wiki (Zero to Hero)

Explore os capítulos abaixo em ordem para dominar desde a arquitetura watchOS até cada equação do Fragment Shader:

| Capítulo | Tópico | O que você vai aprender |
| :---: | :--- | :--- |
| **01** | **[1. 🏗️ Arquitetura do Sistema e Pipeline de Dados](1.-🏗️-Arquitetura-do-Sistema-e-Pipeline-de-Dados)** | Por que usamos `SKShader` no watchOS, diagramas de camadas, sequência de 60 FPS e máquina de estados de humor. |
| **02** | **[2. 📐 SDF (Signed Distance Fields): Do Zero ao Avançado](2.-📐-SDF-(Signed-Distance-Fields):-Do-Zero-ao-Avançado)** | Intuição matemática de SDFs ($d < 0, d = 0, d > 0$), derivação de `sdCircle` e dedução geométrica passo a passo de `sdRoundBox`. |
| **03** | **[3. 🧪 A Mágica da Fusão Orgânica: Smooth Minimum (smin)](3.-🧪-A-Mágica-da-Fusão-Orgânica:-Smooth-Minimum-(smin))** | União booleana rígida (`min`) vs. fusão líquida (`smin`), dedução da parábola de Inigo Quilez e mistura contínua de cores (`blend`). |
| **04** | **[4. 💧 Shader Liquid Glass: Da Forma 2D para a Óptica 3D](4.-💧-Shader-Liquid-Glass:-Da-Forma-2D-para-a-Óptica-3D)** | Gradiente 2D por diferenças finitas, reconstrução da normal 3D, refração com dispersão cromática RGB, Blinn-Phong, Fresnel e Anti-Aliasing. |
| **05** | **[5. 😊 Rosto Kawaii 100% Procedural no Shader](5.-😊-Rosto-Kawaii-100%25-Procedural-no-Shader)** | Deslocamento elástico (`pullOffset`), simetria de quadrantes, bochechas coradas, olhos que piscam vs. arcos felizes (`^ ^`) e boca parabólica. |
| **06** | **[6. 🎢 Física de Mola 360°, Squash & Stretch e Interação](6.-🎢-Física-de-Mola-360°,-Squash-&-Stretch-e-Interação)** | Lei de Hooke subamortecida ($\zeta \approx 0.4$), conservação visual de volume, queda da gota de snack, Digital Crown e Haptics. |
| **07** | **[7. 📊 Tabela Completa de Uniformes (CPU → GPU)](7.-📊-Tabela-Completa-de-Uniformes-(CPU-→-GPU))** | Referência detalhada dos 15 `SKUniform`s que conectam o SwiftUI/SpriteKit ao Fragment Shader a cada frame. |
| **08** | **[8. 🛠️ Guia Prático: Como Experimentar e Customizar](8.-🛠️-Guia-Prático:-Como-Experimentar-e-Customizar)** | Receitas práticas para criar novas essências, ajustar a elasticidade da mola e calibrar o efeito óptico Liquid Glass. |

---

## 📂 Estrutura de Arquivos do Repositório

* [`JellyPetWatchApp.swift`](https://github.com/filipecancio/JellyPetWatch/blob/main/JellyPetWatch/JellyPetWatchApp.swift) — Ponto de entrada `@main` do app watchOS.
* [`Models/JellyPetState.swift`](https://github.com/filipecancio/JellyPetWatch/blob/main/JellyPetWatch/Models/JellyPetState.swift) — Estado `@Observable`, essências cromáticas, partículas e haptics.
* [`Views/JellyPetWatchScreen.swift`](https://github.com/filipecancio/JellyPetWatch/blob/main/JellyPetWatch/Views/JellyPetWatchScreen.swift) — HUD Liquid Glass e integração com a Digital Crown.
* [`Components/JellyPetMembraneView.swift`](https://github.com/filipecancio/JellyPetWatch/blob/main/JellyPetWatch/Components/JellyPetMembraneView.swift) — Ponte SwiftUI ↔ SpriteKit (`SKScene`) e motor físico 60 FPS.
* [`Shaders/JellyPetSDFShader.swift`](https://github.com/filipecancio/JellyPetWatch/blob/main/JellyPetWatch/Shaders/JellyPetSDFShader.swift) — Código-fonte GLSL/Metal do Fragment Shader procedural.
* [`Shaders/JellyPetMembrane.metal`](https://github.com/filipecancio/JellyPetWatch/blob/main/JellyPetWatch/Shaders/JellyPetMembrane.metal) — Implementação de referência Metal (`sdRoundBox`, `sdCircle`, `smin`).
