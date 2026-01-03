# InfinitePay 3D Assets CDN

Repositório dedicado para hospedar assets 3D (GLB) e Rive que não são compatíveis diretamente com o Webflow.

## 🚀 Como Usar

### URLs dos Assets

Após ativar o GitHub Pages, os assets ficam disponíveis em:

```
https://[seu-usuario].github.io/ip-3d-assets/models/[nome-do-arquivo].glb
https://[seu-usuario].github.io/ip-3d-assets/rive/[nome-do-arquivo].riv
```

### Exemplo no Three.js

```javascript
const ASSETS_BASE = 'https://[seu-usuario].github.io/ip-3d-assets/';

const loader = new GLTFLoader();
loader.load(
    ASSETS_BASE + 'models/iphone.glb',
    (gltf) => {
        scene.add(gltf.scene);
    }
);
```

### Exemplo no Rive

```javascript
const rive = new Rive({
    src: 'https://[seu-usuario].github.io/ip-3d-assets/rive/ip_telas_lp_teste.riv',
    canvas: document.getElementById('riveCanvas'),
    autoplay: true,
});
```

## 📁 Estrutura

```
ip-3d-assets/
├── models/           # Arquivos GLB (modelos 3D)
│   └── iphone.glb
├── rive/             # Arquivos Rive
│   └── ip_telas_lp_teste.riv
├── index.html        # Página de preview/teste
└── README.md
```

## ⚙️ Setup do GitHub Pages

1. Vá em **Settings** → **Pages**
2. Em **Source**, selecione **Deploy from a branch**
3. Selecione a branch `main` e pasta `/ (root)`
4. Clique em **Save**

Após alguns minutos, o site estará disponível em:
`https://[seu-usuario].github.io/ip-3d-assets/`

## 🔧 Atualizando Assets

1. Substitua o arquivo na pasta correspondente (`models/` ou `rive/`)
2. Commit e push para o GitHub
3. Aguarde alguns segundos para o GitHub Pages atualizar

## 📋 Assets Disponíveis

### Modelos 3D

| Arquivo | Descrição | Tamanho |
|---------|-----------|---------|
| `iphone.glb` | iPhone para seção Missions | ~360KB |

### Rive

| Arquivo | Descrição |
|---------|-----------|
| `ip_telas_lp_teste.riv` | Animações das telas do celular |

## 🔗 Uso no Webflow

No componente `missions-steps.html` ou qualquer embed do Webflow, use a URL completa:

```javascript
const MODEL_URL = 'https://[seu-usuario].github.io/ip-3d-assets/models/iphone.glb';
const RIVE_URL = 'https://[seu-usuario].github.io/ip-3d-assets/rive/ip_telas_lp_teste.riv';
```

---

**Projeto**: LP Moedas InfinitePay  
**Mantido por**: Time de Design/Dev

