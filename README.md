# iamworkingperson

Jobcan の打刻を行う。手動実行は `./bin/punch`、ログイン確認は `./bin/check`（`screenshot.png` を保存）。

定時実行はこのリポジトリでは行わない。マシン側の systemd user timer（`~/.local/bin/iwp-punch`、平日 9:00 / 18:00）が実行する。
