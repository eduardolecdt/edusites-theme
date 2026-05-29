# Instalando o EduSites Theme no VS Code

## 1. Pelo Marketplace (após publicado)

1. Abra a aba **Extensions** (`Cmd/Ctrl + Shift + X`).
2. Pesquise por **EduSites**.
3. Clique em **Install**.
4. `Cmd/Ctrl + K` depois `Cmd/Ctrl + T` → selecione **EduSites Dark** ou **EduSites Light**.

## 2. Via arquivo `.vsix`

```bash
npm install -g @vscode/vsce
vsce package
code --install-extension edusites-theme-1.0.0.vsix
```

## 3. Modo de desenvolvimento (para testar localmente)

1. Abra esta pasta no VS Code:
   ```bash
   code .
   ```
2. Pressione **F5** — abre uma janela **Extension Development Host**.
3. Nessa janela: `Cmd/Ctrl + K` depois `Cmd/Ctrl + T` → selecione o tema.

## 4. Link simbólico (instalação local permanente)

```bash
ln -s "$(pwd)" ~/.vscode/extensions/edusites-theme
```

Reinicie o VS Code e selecione o tema normalmente.
