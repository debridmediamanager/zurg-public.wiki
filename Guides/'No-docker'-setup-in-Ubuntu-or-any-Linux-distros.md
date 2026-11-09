# Basic setup on Ubuntu or another Linux distro

1. [Download zurg](https://github.com/debridmediamanager/zurg-testing/tree/main/releases) and unzip it.
2. Create `config.yml` and [copy the example](https://raw.githubusercontent.com/debridmediamanager/zurg-testing/main/config.yml) into it. Add your Real-Debrid token.
3. Install rclone with `sudo apt install rclone` if needed. Check it with `rclone version`.
4. Create an rclone config with `mkdir -p $HOME/.config/rclone/` and `nano $HOME/.config/rclone/rclone.conf`. [Copy the example](https://raw.githubusercontent.com/debridmediamanager/zurg-testing/main/rclone.conf) and replace `http://zurg:9999` with `http://localhost:9999`.
5. Create the mount with `sudo mkdir -p /mnt/zurg` and `sudo chown $USER:$(id -gn) /mnt/zurg`.
6. Start zurg with `./zurg-linux-amd64` or the binary for your platform.
7. Mount it with `rclone mount zurg: /mnt/zurg --dir-cache-time 30s --allow-other --daemon -v`.

Use `tmux` to keep the processes running. Docker is another option.
