How to run the script on the background:
1. Set your environment variable OBSIDIAN_VAULT_PATH
2. Test it with deameon: ./obsidian-git-sync.sh --daemon
3. If that succeeds, move to the next step where you will do "run and forget": nohup ./obsidian-git-sync.sh --daemon > /dev/null 2>&1 &
   
