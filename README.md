# test-linuxaid

Standalone LinuxAid Hiera config repository synced by `gfetch` on `puppetserver-asif-test` (`kam-obmondo-com`) into `/etc/puppetlabs/code/hiera-data/main`.

## Layout

- `agents/<certname>.yaml` — per-node roles (`classes:`) and Hiera overrides
- `global.yaml` — global overrides applied to all nodes
- `tags.yaml` — optional tag mapping read by `linuxaid_enc.rb`
