## backup production canister (`power-equalizer: feature/backup-clowns`)
- [x] backup production clowns state (`npm run clown-backup`)
- [x] backup asset order
- [x] deploy new canister (`npm run replica && npm run deploy`)
- [x] restore state backup to that canister (`npm run restore -- --file 2023-05-26_19-11-05.json --pem "$(dfx identity export default)"`)
- [x] backup local state (`npm run backup`)
- [x] compare local backup with production backup (`npm run test-clown`, make sure file names in `test-clown.ts` are correct)

## upgrade production canister (`clown-skateboards: main`)
- [x] backup clowns state (`npm run clown-backup` in `power-equalizer: feature/backup-clowns`)
- [x] stop canister (`dfx canister --network ic stop production`)
- [x] upgrade clowns canister (`DFX_MOC_PATH="$(vessel bin)/moc" dfx deploy --network ic --argument '(principal "2v5zm-uaaaa-aaaae-qaewa-cai")' production`)
- start canister
- backup state (`npm run backup -- --network ic --chunk-size 5000`)
- compare state with first backup 

## disaster recovery (`main`)
- install clean from main branch
- recover canister from backup (set recover flag)
- upload assets, including placeholder ( cant be parallelised to retain order)