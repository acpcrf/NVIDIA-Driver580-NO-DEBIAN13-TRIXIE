# Driver NVIDIA 580.xx no Debian 13 (Trixie)

Guia objetivo para compilar, instalar, validar e proteger o driver proprietário NVIDIA **580.196.07** a partir do empacotamento Debian no Salsa (`franklin/*`), com suporte 32 bits (`i386`) para Steam/jogos e recuperação do KDE Plasma.

> **Ambiente testado:** Debian 13 (Trixie) • Kernel `6.12.122+deb13-amd64` • KDE Plasma 6 (Wayland) • NVIDIA GeForce GTX 750 (4 GB)

---

## 1. Diagnóstico prévio do sistema

Antes de compilar, verifique kernel, headers, Secure Boot, GPU, sessão gráfica e pacotes NVIDIA existentes:

```bash
uname -r
dpkg -l | grep -E 'linux-image|linux-headers'
dpkg --print-foreign-architectures
echo "Sessao: $XDG_SESSION_TYPE"
mokutil --sb-state 2>/dev/null || echo "mokutil nao instalado"
lspci -nnk | grep -A3 -E "VGA|3D"
lsmod | grep -E "nvidia|nouveau" || echo "Nenhum modulo carregado"
dpkg -l | grep -i nvidia || echo "Nenhum pacote nvidia instalado"
```

**Checklist antes de prosseguir:**
- A versão de `linux-headers-*` deve coincidir exatamente com `uname -r`.
- Com `SecureBoot disabled`, não é necessário assinar módulos (MOK).
- Anote se a sessão é `wayland` ou `x11`.

---

## 2. Ferramentas básicas

```bash
cd ~
sudo apt update
sudo apt install -y build-essential fakeroot debhelper git wget
```

---

## 3. Compilação dos pacotes auxiliares

Os `.deb` são gerados diretamente na pasta pai (`~`).

```bash
cd ~
sudo apt install -y m4 pkgconf libtirpc-dev libgl-dev libgtk-3-dev libjansson-dev libwayland-dev libvdpau-dev libvulkan-dev libxv-dev libxxf86vm-dev xserver-xorg-dev

# NVIDIA Modprobe
git clone --branch 580 https://salsa.debian.org/franklin/nvidia-modprobe.git
(cd nvidia-modprobe && dpkg-buildpackage -rfakeroot -us -uc -b)

# NVIDIA Persistenced
git clone --branch 580 https://salsa.debian.org/franklin/nvidia-persistenced.git
(cd nvidia-persistenced && dpkg-buildpackage -rfakeroot -us -uc -b)

# NVIDIA Settings
git clone --branch 580 https://salsa.debian.org/franklin/nvidia-settings.git
(cd nvidia-settings && dpkg-buildpackage -rfakeroot -us -uc -b)
```

---

## 4. Compilação do driver principal (580.196.07)

Clone o repositório e confira a versão exigida em `debian/changelog` antes de baixar o arquivo `.run`:

```bash
cd ~
git clone --branch 580 https://salsa.debian.org/franklin/nvidia-graphics-drivers.git
cd ~/nvidia-graphics-drivers
head -n 5 debian/changelog
```

> **Nota sobre versões futuras:** o branch `580` no Salsa pode ser atualizado com o tempo. Caso o `debian/changelog` mostre uma versão diferente de `580.196.07`, substitua o número da versão no link do `wget` abaixo (e também no comando de `apt-mark hold` na Seção 9).

Baixe o `.run` com a **mesma versão** do `debian/changelog` e compile:

```bash
mkdir -p amd64
wget -P amd64 https://us.download.nvidia.com/XFree86/Linux-x86_64/580.196.07/NVIDIA-Linux-x86_64-580.196.07.run
sudo apt install -y dh-sequence-dkms dh-exec libnvidia-egl-wayland1 libvulkan1 libxext6 po-debconf quilt xz-utils zstd linux-headers-amd64 libglvnd-dev
dpkg-buildpackage -rfakeroot -us -uc -b
```

Ao final, o terminal deve exibir `upload apenas-binário` sem erros.

---

## 5. Separação e instalação dos pacotes `.deb` (`amd64`)

Separe pacotes de debug (`*-dbgsym`) e o código-fonte do kernel (`nvidia-kernel-source`, pois o DKMS já será usado):

```bash
cd ~
mkdir -p ~/debs-extra
mv *-dbgsym_*.deb nvidia-kernel-source_*.deb ~/debs-extra/
sudo apt install ./*.deb
```

> **Nota:** o aviso do APT sobre o usuário `_apt` não conseguir acessar arquivos em `/home/<usuario>/` é inofensivo; o APT lê os `.deb` como `root` e conclui normalmente.

Confirme se o DKMS compilou o módulo para o kernel em uso:

```bash
dkms status
```

Saída esperada: `nvidia-current/580.196.07, <kernel>, x86_64: installed`.

---

## 6. Configuração para Wayland e atualização do initramfs

```bash
echo 'options nvidia-drm modeset=1 fbdev=1' | sudo tee /etc/modprobe.d/nvidia-wayland.conf
sudo update-initramfs -u -k "$(uname -r)"
```

---

## 7. Reinicialização e validação pós-instalação

O `nvidia-smi` falha antes do reboot enquanto o `nouveau` estiver carregado. Reinicie:

```bash
sudo reboot
```

Após o login, valide driver, kernel, DRM/Wayland, Vulkan e painel gráfico:

```bash
nvidia-smi
lspci -nnk | grep -A3 -E "VGA|3D"
sudo cat /sys/module/nvidia_drm/parameters/modeset /sys/module/nvidia_drm/parameters/fbdev
vulkaninfo --summary 2>/dev/null || (sudo apt install -y vulkan-tools && vulkaninfo --summary)
which nvidia-settings && dpkg -l | grep nvidia-settings
```

**Resultados esperados:**
- `nvidia-smi`: exibe a GPU e `Driver Version: 580.196.07`.
- `lspci -nnk`: `Kernel driver in use: nvidia`.
- `modeset` e `fbdev`: ambos retornam `Y`.
- `vulkaninfo --summary`: GPU NVIDIA listada como `GPU0` (`DRIVER_ID_NVIDIA_PROPRIETARY`, `driverInfo = 580.196.07`).
- `nvidia-settings`: instalado em `/usr/bin/nvidia-settings` (no Wayland, é normal ter menos controles do que no X11 e exibir `Operating System: Linux-Unknown`).

---

## 8. Suporte 32 bits (`i386`) para Steam e jogos

> **Atenção:** não instale `nvidia-driver-libs:i386` direto dos repositórios oficiais do Debian Trixie — a diferença de versão tentará remover o driver `580.196.07-1.0` local.

### Opção A — Compilar e instalar bibliotecas `:i386` localmente

1. **Habilite a arquitetura `i386` e instale as dependências de build (incluindo `binutils-i686-linux-gnu` para o `i686-linux-gnu-objdump`):**

   ```bash
   sudo dpkg --add-architecture i386
   sudo apt update
   sudo apt install -y libglvnd-dev:i386 libxext6:i386 libvulkan1:i386 libc6:i386 binutils-i686-linux-gnu
   ```

2. **Remova as 3 entradas exclusivas de 64 bits que quebram o `dh_install` em `i386`:**

   ```bash
   cd ~/nvidia-graphics-drivers
   sed -i '/libnvidia-present\.so/d; /libnvidia-sandboxutils\.so/d; /libnvidia-nvvm70\.so/d' \
     debian/libnvidia-glcore.install \
     debian/libcuda1.install \
     debian/libnvidia-nvvm4.install
   ```

3. **Compile os pacotes `:i386`:**

   ```bash
   dpkg-buildpackage -rfakeroot -us -uc -b -ai386 -d -nc
   ```

4. **Separe `*-dbgsym` e `nvidia-libopencl1` antes de instalar:**

   > **Regra crítica:** **não instale `nvidia-libopencl1_*_i386.deb`**. Ele conflita com o `ocl-icd-libopencl1` padrão do Debian e pode provocar a remoção em cascata do ambiente KDE Plasma (`task-kde-desktop`, `kde-standard`, `dolphin`, `konsole`, `ffmpeg`, etc.).

   ```bash
   cd ~
   mv *-dbgsym_*_i386.deb nvidia-libopencl1_*_i386.deb ~/debs-extra/ 2>/dev/null || true
   ls -la ./*_i386.deb   # Confira se nenhum dbgsym ou nvidia-libopencl1 permaneceu aqui
   sudo apt install ./*_i386.deb
   ```

5. **Valide o alinhamento `amd64` + `i386` e instale a Steam:**

   ```bash
   dpkg -l | grep -E "nvidia-driver-libs|libglx-nvidia0|nvidia-vulkan-icd"
   sudo apt install steam-installer
   ```

   Tanto `:amd64` quanto `:i386` devem aparecer com status `ii` na versão `580.196.07-1.0`.

   *(Para limpar as edições no repositório depois de guardar os `.deb`, rode `git checkout -- debian/` dentro de `~/nvidia-graphics-drivers`.)*

### Opção B — Steam via Flatpak

Alternativa isolada que dispensa compilar pacotes `:i386`, usando runtime 32 bits e extensão NVIDIA próprios do Flatpak.

---

## 9. Proteção contra atualizações do APT (`hold` / `unhold`)

Para impedir que `apt upgrade` ou `apt full-upgrade` substitua ou remova os pacotes `580.196.07-1.0` locais:

### Bloquear todos os pacotes da versão local

```bash
dpkg-query -W -f='${binary:Package} ${Version}\n' | awk '$2 == "580.196.07-1.0" {print $1}' | xargs -r sudo apt-mark hold
```

> **Dica:** os pacotes auxiliares compilados na Seção 3 (`nvidia-modprobe`, `nvidia-persistenced`, `nvidia-settings`) podem ter strings de versão diferentes de `580.196.07-1.0`. Se desejar congelá-los também, adicione-os explicitamente:
> ```bash
> sudo apt-mark hold nvidia-modprobe nvidia-persistenced nvidia-settings
> ```

### Conferir e testar a proteção

```bash
apt-mark showhold | sort
sudo apt upgrade -s
```

O `apt upgrade -s` deve manter todos os pacotes retidos sem propor remoção ou substituição.

> **Kernel:** o `apt-mark hold` não impede o DKMS de recompilar automaticamente o módulo `nvidia-current` quando o Debian atualizar o kernel `6.12.xxx` (desde que `linux-headers-amd64` permaneça instalado).

### Desbloquear quando quiser atualizar para uma nova versão do Salsa

Antes de instalar os novos `.deb` compilados de uma versão futura:

```bash
apt-mark showhold | xargs -r sudo apt-mark unhold
```

---

## 10. Reconstrução do KDE Plasma (caso pacotes sejam removidos)

Se aplicativos do KDE (Dolphin, Discover, Spectacle, Konsole, Kate, Kdenlive etc.) sumirem após alguma instalação de dependências ou pacotes `:i386`:

1. **Verifique o histórico do APT para identificar o que saiu:**

   ```bash
   grep -E "Start-Date|Commandline|Remove:|Purge:" /var/log/apt/history.log | tail -n 25
   ```

2. **Não rode `sudo apt autoremove`:** pacotes listados como "não mais requeridos" (como `kdenlive-data`, `libmlt-data`, `oxygen-icon-theme`) são dependências do KDE que serão reaproveitadas na reinstalação.

3. **Simule a restauração antes de aplicar (verifique se nenhum pacote NVIDIA retido será removido):**

   ```bash
   sudo apt install -s task-kde-desktop kde-standard kde-plasma-desktop dolphin plasma-discover kde-spectacle ffmpeg kdenlive
   ```

4. **Se a simulação não remover bibliotecas gráficas NVIDIA (`nvidia-driver-libs`, `libglx-nvidia0`, `nvidia-vulkan-icd`, `libegl-nvidia0`), execute a instalação:**

   ```bash
   sudo apt install task-kde-desktop kde-standard kde-plasma-desktop dolphin plasma-discover kde-spectacle ffmpeg kdenlive
   ```

---

## 11. Manutenção rápida

- **Backup:** mantenha os `.deb` compilados (e `~/debs-extra`) salvos caso precise reinstalar em outra máquina ou recuperar o sistema sem recompilar.
- **Atualizações de kernel:** garanta que `linux-headers-amd64` continue instalado para o DKMS recompilar o módulo a cada novo kernel `6.12.xxx`.