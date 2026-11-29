# MapsIF - Guia Interativo do IFPB Santa Luzia

<p align="center">
  <img src="assets/geral_logo_mapsif_verde.png" width="150" alt="Logo do MapsIF">
</p>

<p align="center">
  <b>Conheça o campus do IFPB Santa Luzia em 360°, direto do celular.</b>
</p>

<p align="center">
  <a href="https://macedev-br.github.io/mapsif/"><b>Acessar o site</b></a> ·
  <a href="https://github.com/macedev-br/mapsif/releases/latest/download/mapsif.apk"><b>Baixar o APK</b></a> ·
  <a href="https://macedev-br.github.io/mapsif/pages/como-instalar.html"><b>Como instalar</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/Java-Android-ED8B00?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Tour-360%C2%B0-4FAF79" alt="Tour 360°">
</p>

---

## Sobre o projeto

O **MapsIF** é um aplicativo Android que permite explorar o campus do IFPB Santa Luzia por meio de um tour virtual 360°. Você escolhe o bloco e o andar, toca no ambiente que quer conhecer e entra nele pelo celular.

Foi desenvolvido como Projeto de Conclusão do Curso Técnico de Informática do IFPB Santa Luzia (turma 2024-2026) e **foi exposto na Semana da Tecnologia do IFPB Santa Luzia**.

## Demonstração

O app tem modo claro e escuro, e as imagens abaixo seguem o tema do seu GitHub.

<table>
  <tr>
    <td align="center" valign="top" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/readme/escuro-1.webp">
        <img src="assets/readme/claro-1.webp" width="190" alt="Menu por blocos e andares no MapsIF">
      </picture>
      <br><sub>Menu por blocos e andares</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/readme/escuro-2.webp">
        <img src="assets/readme/claro-2.webp" width="190" alt="Lista de ambientes no MapsIF">
      </picture>
      <br><sub>Lista de ambientes</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/readme/escuro-3.webp">
        <img src="assets/readme/claro-3.webp" width="190" alt="Detalhe do ambiente no MapsIF">
      </picture>
      <br><sub>Detalhe do ambiente</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/readme/escuro-4.webp">
        <img src="assets/readme/claro-4.webp" width="190" alt="Tour 360° no MapsIF">
      </picture>
      <br><sub>Tour 360°</sub>
    </td>
  </tr>
</table>

Quer ver em movimento? O [site do MapsIF](https://macedev-br.github.io/mapsif/#app) tem o vídeo de demonstração do aplicativo.

## Como instalar

1. [Baixe o APK](https://github.com/macedev-br/mapsif/releases/latest/download/mapsif.apk) pelo celular Android (versão 8.0 ou superior).
2. Abra o arquivo e, se o Android pedir, permita a instalação de apps desta fonte.
3. Toque em **Instalar** (se o Play Protect avisar, escolha *Instalar mesmo assim*).
4. Abra o MapsIF e comece a explorar.

Passo a passo com imagens: [página de instalação](https://macedev-br.github.io/mapsif/pages/como-instalar.html). Todas as versões ficam na página de [Releases](https://github.com/macedev-br/mapsif/releases).

## Para desenvolvedores

Clone o repositório e gere o APK de debug:

```bash
git clone https://github.com/macedev-br/mapsif.git
cd mapsif
./gradlew assembleDebug  # Gera o APK de debug
```

## Tecnologias

- **Java** com Android SDK 37 (mínimo: SDK 26, Android 8.0)
- **Pannellum** - visualização 360° via WebView
- **Material Design Components**
- **Lucide Icons** - ícones
- **Glide** - carregamento eficiente de imagens
- **Gradle Version Catalog** - gerenciamento de dependências

## Sobre o site

O [site do MapsIF](https://macedev-br.github.io/mapsif/) tem fins educacionais: mostrar na prática como é o aplicativo e ensinar a baixá-lo e usá-lo. Nele você encontra:

- Informações sobre o projeto e sua equipe
- Demonstração do tour virtual 360°
- Instruções para download e instalação do APK
- Detalhes sobre as tecnologias utilizadas

## Equipe

| Nome | Função |
| --- | --- |
| **Lucas Emanuel Nóbrega de Macêdo** | Desenvolvimento Android |
| **Iasmim Anahí Alves Silva** | Desenvolvimento Android e UI/UX |
| **Prof. Dr. Antonio Alexandre Moura Costa** | Orientador |
