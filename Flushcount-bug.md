`root@vialectrumx:~# docker exec -it b473aec6c3fd sh`
`/data # ls`
`COIN                          electrumx.key                 hist                          utxo`
`electrumx.crt                 electrumx_compact_history.py  meta`
`/data # python`
`python             python-config      python3            python3-config     python3.7          python3.7-config   python3.7m         python3.7m-config`
`/data # python3.7 electrumx_compact_history.py `
`INFO:root:Starting history compaction...`
`INFO:electrumx.server.db.DB:switching current directory to /data`
`INFO:electrumx.server.db.DB:using leveldb for DB backend`
`Traceback (most recent call last):`
  `File "electrumx_compact_history.py", line 73, in main`
    `loop.run_until_complete(compact_history())`
  `File "/usr/local/lib/python3.7/asyncio/base_events.py", line 584, in run_until_complete`
    `return future.result()`
  `File "electrumx_compact_history.py", line 51, in compact_history`
    `await db.open_for_compacting()`
  `File "/usr/local/lib/python3.7/site-packages/electrumX-1.9.2-py3.7.egg/electrumx/server/db.py", line 137, in open_for_compacting`
    `await self._open_dbs(True, True)`
  `File "/usr/local/lib/python3.7/site-packages/electrumX-1.9.2-py3.7.egg/electrumx/server/db.py", line 113, in _open_dbs`
    `self.utxo_db = self.db_class('utxo', for_sync)`
  `File "/usr/local/lib/python3.7/site-packages/electrumX-1.9.2-py3.7.egg/electrumx/server/storage.py", line 31, in __init__`
    `self.open(name, create=self.is_new)`
  `File "/usr/local/lib/python3.7/site-packages/electrumX-1.9.2-py3.7.egg/electrumx/server/storage.py", line 83, in open`
    `max_open_files=mof)`
  `File "plyvel/_plyvel.pyx", line 247, in plyvel._plyvel.DB.__init__`
  `File "plyvel/_plyvel.pyx", line 88, in plyvel._plyvel.raise_for_status`
`plyvel._plyvel.IOError: b'IO error: lock utxo/LOCK: Resource temporarily unavailable'`
`CRITICAL:root:History compaction terminated abnormally`
`/data # `
