## backup production canister (`feature/backup-clowns`)
- backup clowns state (`npm run clown-backup`)
- backup asset order
- deploy new canister with current `main` branch of clown repo
- restore state backup to that canister
- backup again and compare the outcome to the first backup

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