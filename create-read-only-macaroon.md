`network=bitcoin && chain=main && sudo sh -c "cat /mnt/hdd/lnd/data/chain/${network}/${chain}net/readonly.macaroon > /home/admin/.lnd/data/chain/${network}/${chain}net/admin.macaroon"`


`nano ./config.scripts/bonus.lndconnect.sh`

jump to line 212 with CTRL + _
add the option:
`--readonly`