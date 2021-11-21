## Replacing elogind with seatd

`elogind` setups `XDG_RUNTIME_DIR` which is needs to be set for `wayfire` or other wlroot-based compositors

Create a seatd service that creates `/run/user` with permissions 770 and runs `seatd -g seat`. There should be a group called _seat_ with a GID of 28. Any users that will need a seat managed by seatd should be part of this group. Each user should have a `.bashrc` that creates a directory `/run/user/$(id -u)` with permissions 700 and sets `XDG_RUNTIME_DIR=/run/user/$(id -u)`

An example to add to `.bashrc`:
```
# Setup XDG_RUNTIME_DIR
if [[ ! -e /run/user/$(id -u) ]]; then
        install -m0770 -d /run/user/$(id -u)
        touch /run/user/$(id -u)/created_by_bashrc
fi
export XDG_RUNTIME_DIR="/run/user/$(id -u)"

```

## Setting up sudo to allow only users of group sudo

Make a group sudo with GID of 27. All users that will use sudo should be part of this group.
Via `visudo`, uncomment this line:
```
# %sudo ALL=(ALL) ALL
```