# ligafoot-kits
LigaFoot Kits

Repositório para hospedar imagens de camisas personalizadas (kit1 e kit2) com URLs fixas via GitHub Pages para uso em MODs do LigaFoot Manager.

Repository for hosting custom jersey images (kit1 and kit2) with fixed URLs via GitHub Pages for use in LigaFoot Manager MODs.

🇧🇷 Português

Estrutura do repositório

Mantenha sempre os mesmos nomes de arquivo (sem ano no nome) para que os links nunca mudem entre temporadas:

ligafoot-kits/
├── README.md
├── kit1.png              # Camisa de casa (clube principal)
├── kit2.png              # Camisa de fora (clube principal)
└── seu-clube/            # (Opcional) Pasta para outros clubes
    ├── kit1.png
    └── kit2.png


Especificações das imagens

De acordo com o esquema oficial de MOD do LigaFoot:

Formato: PNG ou WEBP (link direto https://).

Enquadramento: camisa isolada, vista frontal.

Fundo: transparente (recomendado).

Resolução sugerida: 512×512 px (leve para carregamento rápido).

URLs fixas (GitHub Pages)

Após ativar Settings → Pages → Branch: main / / (root), seus links ficam no formato:

Casa (kit1): https://SEU-USUARIO.github.io/ligafoot-kits/kit1.png

Fora (kit2): https://SEU-USUARIO.github.io/ligafoot-kits/kit2.png

Exemplo de JSON para o LigaFoot

No editor do jogo (JSON e IA → Colar JSON):

{
  "format": "ligafoot-mod",
  "version": 1,
  "forceRuler": "ea",
  "teams": {
    "ID-DO-CLUBE": {
      "kit1": "https://SEU-USUARIO.github.io/ligafoot-kits/kit1.png",
      "kit2": "https://SEU-USUARIO.github.io/ligafoot-kits/kit2.png"
    }
  }
}


Como atualizar a camisa a cada temporada

Crie o novo uniforme no seu editor (Photoshop, Canva, Figma etc.) e exporte com o mesmo nome (kit1.png ou kit2.png).

No repositório do GitHub, clique em Add file → Upload files, arraste os novos arquivos e clique em Commit changes para substituir os antigos.

Aguarde 1 a 2 minutos para o GitHub Pages publicar a atualização.

Recarregue o jogo (Ctrl+F5 no navegador ou feche e reabra o app) para atualizar o cache.

🇺🇸 English

Repository structure

Always keep the exact same filenames (no year in the filename) so the URLs stay fixed across seasons:

ligafoot-kits/
├── README.md
├── kit1.png              # Home shirt (main club)
├── kit2.png              # Away shirt (main club)
└── your-club/            # (Optional) Subfolder for additional clubs
    ├── kit1.png
    └── kit2.png


Image specifications

Based on the official LigaFoot MOD JSON schema:

Format: PNG or WEBP (direct https:// URL).

Framing: shirt alone, front view.

Background: transparent (recommended).

Suggested resolution: 512×512 px (lightweight for fast loading).

Fixed URLs (GitHub Pages)

After enabling Settings → Pages → Branch: main / / (root), your fixed URLs will be:

Home (kit1): https://YOUR-USERNAME.github.io/ligafoot-kits/kit1.png

Away (kit2): https://YOUR-USERNAME.github.io/ligafoot-kits/kit2.png

Example LigaFoot JSON

In the game editor (JSON e IA → Colar JSON):

{
  "format": "ligafoot-mod",
  "version": 1,
  "forceRuler": "ea",
  "teams": {
    "CLUB-ID": {
      "kit1": "https://YOUR-USERNAME.github.io/ligafoot-kits/kit1.png",
      "kit2": "https://YOUR-USERNAME.github.io/ligafoot-kits/kit2.png"
    }
  }
}


How to update kits each season

Design the new shirt in your preferred editor (Photoshop, Canva, Figma, etc.) and export it using the exact same filename (kit1.png or kit2.png).

In the GitHub repository, click Add file → Upload files, drag the new files in, and click Commit changes to overwrite the old ones.

Wait 1 to 2 minutes for GitHub Pages to publish the changes.

Refresh the game (Ctrl+F5 in the browser, or close and reopen the app) to clear the cache.
