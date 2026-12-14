# Câmera e galeria

Aplicativo mobile que alterna entre as câmeras do dispositivo e exibe miniaturas das mídias organizadas por álbum.

## Funcionalidades

- Pré-visualização da câmera frontal ou traseira.
- Solicitação de permissões para a câmera e a biblioteca de mídia.
- Listagem de álbuns com contagem de itens e miniaturas.

## Tecnologias

TypeScript, React Native, Expo SDK 51, Expo Router, Expo Camera e Expo Media Library.

## Compatibilidade

**🟡 Depende de dispositivo e permissões.** Expo SDK 51 (`~51.0.7` no manifesto e `51.0.7` no lockfile), React Native `0.74.1`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=18`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

A câmera depende de `expo-camera` e a galeria de `expo-media-library`. Em `app/(tabs)/explore.tsx`, `getAlbums()` acessa `permissionResponse.status` antes de garantir que a resposta existe e segue para a leitura mesmo se o pedido for negado.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Camera_Galeria.git
cd Camera_Galeria
npm ci --legacy-peer-deps
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 51 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Teste em um Android com câmera e pelo menos uma foto. Verifique separadamente o primeiro acesso, a permissão negada, a troca de câmera e a abertura de um álbum.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
