## Script Watcher Roadmap
1. Internal refactor/cleanup
2. Integrate `pdb` debugging
3. Setup pdb browser gui for debugging scripts (there would be a main server and a web socket server for communicating with SW) This would be done using python's `http.server` and or `socket` modules.