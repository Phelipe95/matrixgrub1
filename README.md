<div align="center">

# 💊 MatrixGRUB

### Edição A Escolha

**Windows em uma mão, Ubuntu na outra. A escolha é sua.**

![Prévia do MatrixGRUB](preview/preview.jpg)

![GRUB 2](https://img.shields.io/badge/GRUB-2-00cc33?style=for-the-badge)
![Ubuntu e Debian](https://img.shields.io/badge/Ubuntu_e_Debian-001a08?style=for-the-badge&logo=ubuntu&logoColor=00ff41)
![Resolução](https://img.shields.io/badge/1920x1080-00cc33?style=for-the-badge)

`1 Preparar` → `2 Ajustar` → `3 Instalar` → `4 Reiniciar`

</div>

---

> [!WARNING]
> **No GRUB 2.14 (Ubuntu 26.04), o tema só abre depois do [ajuste do passo 2](#passo-2-ajustar-o-tema).** Sem ele, aparece `error: unrecognized number` e o menu fica sem o tema.

## 🎨 O tema

| Windows ou Ubuntu | Reflexos no chão |
|:---:|:---:|
| <img src="preview/personagem.jpg" width="380" alt="Windows ou Ubuntu"> | <img src="preview/detalhe.jpg" width="380" alt="Reflexos no chão"> |
| De sobretudo e óculos escuros, numa poltrona de couro, com um sistema em cada mão | O azul do Windows e o laranja do Ubuntu refletidos no piso molhado |

- **Menu à esquerda**, em verde, com uma faixa no item escolhido
- **Chuva de código** ao fundo (imagem parada, o GRUB não roda animação)
- **Teclas de atalho** no rodapé

> A prévia é uma simulação. No GRUB, os textos aparecem menores: veja [Limitações](#limitações).

---

# 🚀 Instalação

## Passo 1: preparar

Baixe o tema:

```bash
git clone https://github.com/Phelipe95/matrixgrub1.git
cd matrixgrub1
```

Você precisa de Ubuntu ou Debian com GRUB 2, senha de administrador e as fontes DejaVu:

```bash
sudo apt install grub-common fonts-dejavu-core
```

**Tem o PinGRUB instalado?** Remova antes, porque a configuração dele tem prioridade e este tema não apareceria:

```bash
sudo ./desinstalar.sh   # na pasta do PinGRUB
```

**Para o menu aparecer ao ligar,** abra o arquivo de configuração:

```bash
sudo nano /etc/default/grub
```

Deixe estas linhas assim (o Ubuntu costuma esconder o menu):

```ini
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=10
GRUB_DISABLE_OS_PROBER=false
```

A última faz o GRUB procurar o Windows. Salve com <kbd>Ctrl</kbd>+<kbd>O</kbd>, <kbd>Enter</kbd> e saia com <kbd>Ctrl</kbd>+<kbd>X</kbd>.

## Passo 2: ajustar o tema

Na pasta do tema, rode uma única vez:

```bash
sed -i -E 's/([0-9])\.[0-9]+%/\1%/' theme/theme.txt
```

Isso troca posições como `4.7%` por `4%`, porque o GRUB 2.14 não aceita casas decimais.

## Passo 3: instalar

```bash
chmod +x install.sh uninstall.sh
sudo ./install.sh
```

No fim, deve aparecer:

```text
Tema instalado. Reinicie para ver. Para remover: sudo ./uninstall.sh
```

<details>
<summary>O que o instalador faz?</summary>

<br>

1. Copia o tema para `/boot/grub/themes/matrixgrub/`
2. Gera as fontes no formato do GRUB
3. Guarda uma cópia de `/etc/default/grub`, com data e hora no nome
4. Define o tema e a resolução nesse arquivo
5. Roda o `update-grub`

</details>

## Passo 4: reiniciar

```bash
reboot
```

| Tecla | Ação |
|:---:|---|
| <kbd>↑</kbd> <kbd>↓</kbd> | Escolher o sistema |
| <kbd>Enter</kbd> | Iniciar |
| <kbd>E</kbd> | Editar o item, só para esta vez |
| <kbd>C</kbd> | Abrir o console do GRUB |

> [!IMPORTANT]
> **Usa Windows com BitLocker?** Tenha a chave de recuperação no celular antes de abrir o Windows pelo GRUB, porque ele pode pedi-la. Nada é apagado.

---

## Limitações

| Situação | O que acontece |
|---|---|
| **Secure Boot ligado** | O GRUB recusa as fontes do tema e usa a dele, de 16 pixels. O menu funciona, mas com letras pequenas |
| **Secure Boot desligado** | Título e menu aparecem no tamanho 20, menores que na prévia |
| **As duas versões do MatrixGRUB** | Usam a mesma pasta de instalação, então só uma fica ativa: a última instalada |

> [!CAUTION]
> Não desligue o Secure Boot só por causa do tema. Com BitLocker, isso pode fazer o Windows pedir a chave de recuperação.

## 🩹 Se algo der errado

| O que aconteceu | Como resolver |
|---|---|
| `unrecognized number` ao ligar | Faça o passo 2 e rode `sudo ./install.sh` de novo |
| O menu não aparece | Confira o `GRUB_TIMEOUT_STYLE` do passo 1 e rode `sudo update-grub` |
| Outro tema continua aparecendo | Veja se há um `GRUB_THEME` em `/etc/default/grub.d/`, que tem prioridade |
| O Windows não está na lista | Confira o `GRUB_DISABLE_OS_PROBER` do passo 1 e rode `sudo update-grub` |
| `Fontes DejaVu nao encontradas` | Rode `sudo apt install fonts-dejavu-core` |

## 🗑️ Remover

```bash
sudo ./uninstall.sh
```

Volta ao menu sem tema. As cópias `/etc/default/grub.bak-matrixgrub-*` são mantidas.

## 📁 Estrutura

```text
matrixgrub1/
├── README.md        você está aqui
├── install.sh       instala o tema
├── uninstall.sh     remove o tema
├── preview/         imagens desta página
└── theme/
    ├── background.jpg   imagem de fundo
    ├── select_*.png     faixa do item escolhido
    └── theme.txt        posições, cores e textos
```

---

<div align="center">

**Azul ou laranja? Você tem 10 segundos. ⏳**

</div>
