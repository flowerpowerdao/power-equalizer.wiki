## backup production canister (`feature/backup-clowns`)
- [x] backup clowns state (`npm run clown-backup`)
- [x] backup asset order
- [x] deploy new canister (`npm run replica && npm run deploy`)
- [x] restore state backup to that canister (`npm run restore -- --file 2023-05-26_19-11-05.json --pem "$(dfx identity export default)"`)
- [x] backup again and compare the outcome to the first backup (`npm run backup`)

## upgrade production canister (`main`)
- backup clowns state
- stop canister
- upgrade clowns canister with current main branch of clown repo
- start canister
- backup state
- compare state with first backup 

## disaster recovery (`main`)
- install clean from main branch
- recover canister from backup (set recover flag)
- upload assets, including placeholder ( cant be parallelised to retain order)