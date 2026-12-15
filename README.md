# Arquivos de configuração - i3

Esse repositorio serve para eu explicar e salvar ferramentas que uso para compor meu rice no Debian com i3.

**(Esse repositório contém erros!!! Algumas informações podem não estar totalmente corretas).**

### Fonte

```
# Font for window titles. Will also be used by the bar unless a different font
# is used in the bar {} block below.
font pango:Iosevka Charon 10
```
Podendo observar, esse trecho de ```~/.config/i3/config```, é definido a fonte geral que o sistema poderá usar, essa fonte não será usada em 100% dos apps, mas na sua grande maioria.

### Keybinds

```
# start a terminal
bindsym Control+Mod1+t  exec alacritty
...
# kill focused window
bindsym Mod1+F4 kill
...
# start dmenu (a program launcher)
bindsym $mod+d exec rofi -show drun -show-icons
...
# toggle tiling / floating
bindsym $mod+Shift+space floating toggle
...
# focus the parent container
bindsym $mod+a focus parent
```

Podendo ver, essas keybinds servem para gerenciar janelas, abrir terminal e executar tarefas, e eu irei explicar cada uma.

Control+Mod1+t (ou CTRL+ALT+T) serve para abrir o terminal, o alacritty, ou qualquer terminal de sua preferencia (kitty, ghostty, xterm, konsole...)

Mod1+F4 fecha a janela em foco, como no Windows, de maneira bem pratica

Mod+D abre o menu de aplicativos, Rofi, uma alternativa moderna ao menu de apps do i3, que é obsoleto.

Mod+Shift+Space ativa o modo flutuante de janelas, onde você pode redimensionar e movimentar janelas livremente.

Mod+A seleciona/foca todas as janelas presentes.

### Feh

O Feh, é um VISUALIZADOR DE IMAGENS, usado em ambientes minimalistas, como i3, Sway e outros, podendo ser usado também para carregar o papel de parede sempre que o sistema iniciar com i3.

Exemplo:

```
exec_always --no-startup-id feh --bg-fill ~/Pictures/Wallpapers/wallpaperflare.com_wallpaper.jpg
```

### Polybar

Aqui falamos de coisa boa! O Polybar é uma barra discreta, super minimalista e super personalizavel, com seu arquivo de texto ```~/.config/polybar/config.ini```, você pode customizar o que aparece na sua barra, as cores e fontes.

Uma mini prévia de minha configuração:

```
[colors]
background = #282828
foreground = #ebdbb2

primary = ${colors.blue}

red = #fb4934
yellow = #fabd2f
green = #b8bb26
blue = #83a598
purple = #d3869b
aqua = #8ec07c
gray = #928374
...
modules-left = i3
modules-center = date
modules-right = battery cpu memory
...
[module/battery]
type = internal/battery

battery = BAT0
adapter = AC

full-at = 99
poll-interval = 10

format-charging = <label-charging>
format-discharging = <label-discharging>
format-full = <label-full>

label-charging = BAT %percentage%%
label-discharging = BAT %percentage%%
label-full = BAT FULL

label-charging-foreground = ${colors.foreground}
label-discharging-foreground = ${colors.foreground}
label-full-foreground = ${colors.foreground}
```

Realmente uma otima opção pra quem está querendo montar um ambiente i3.

### Flameshot

Ferramenta de print, configurável e estupidamente simples, basta colocar esse trechinho no seu ```~/.config/i3/config```...

```
bindsym $mod+Shift+Insert exec --no-startup-id  flameshot gui
```

### Redshift

Outra ferramenta simples, mas totalmente opcional.
O Redshift funciona como uma luz noturna, ativando um pouco de luz vermelha conforme sua vontade, com horarios e a força da luz.

Exemplo:

```
exec --no-startup-id /usr/bin/redshift -m randr -l manual:0 -t 5500:5500
```

Você pode modificar a força da luz/temperatura editando os dois numeros, como 4400:4400

### Janelas

Não há muito o que comentar, apenas veja.

```
# Janelas Vermelhas
# client.focused #cc241d #282828 #ebdbb2 #fb4934 #cc241d
# client.unfocused #928374 #282828 #928374 #928374 #928374

# Janelas Amarelas
# client.focused #d79921 #282828 #ebdbb2 #fabd2f #d79921
# client.unfocused #928374 #282828 #928374 #928374 #928374

# Janelas Verdes
# client.focused #98971a #282828 #ebdbb2 #b8bb26 #98971a
# client.unfocused #928374 #282828 #928374 #928374 #928374

# Janelas Azuis
# client.focused #458588 #282828 #ebdbb2 #83a598 #458588
# client.unfocused #928374 #282828 #928374 #928374 #928374

# Janelas Roxas
# client.focused #b16286 #282828 #ebdbb2 #d3869b #b16286
# client.unfocused #928374 #282828 #928374 #928374 #928374

# Janelas Ciano
# client.focused #689d6a #282828 #ebdbb2 #8ec07c #689d6a
# client.unfocused #928374 #282828 #928374 #928374 #928374

# Janelas Brancas
# client.focused #ebdbb2 #282828 #ebdbb2 #ebdbb2 #ebdbb2
# client.unfocused #928374 #282828 #928374 #928374 #928374
```
Essa configuração (no arquivo de configuração do i3) exibe bordas coloridas de sua preferencia pelas janelas, deixando a aparencia do seu desktop ter personalidade.

# Explicando arquivos
- config - configuração do i3 ```(~/.config/i3/config)```
- config.ini - configuração da polybar ```(~/.config/polybar/config.ini)```
- config.rasi - configuração do rofi ```(~/.config/rofi/config.rasi)```
- alacritty.toml - configuração do alacritty ```(~/.config/alacritty/alacritty.toml)```

# Prints
![Print 1](https://file.garden/aWxJgpylm2AE_WmK/2026-12-12_18-23.png)
![Print 2](https://file.garden/aWxJgpylm2AE_WmK/2026-12-12_23-02.png)
![Print 3](https://file.garden/aWxJgpylm2AE_WmK/2026-12-15_15-29.png)

Eu irei deixar os arquivos de configuração públicos nesse repositório, e caso tenha alguma dúvida, me contate pelo Discord, @73ibuprofeno
