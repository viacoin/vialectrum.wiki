docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
rm -rf electrumx/

docker run \
  -v /root/electrumx:/data \
  -e DAEMON_URL=http://rpc:pass@ip:5222 \
  -e COIN=Viacoin \
  -e CACHE_MB=1600 \
  -p 50002:50002 \
  romanornr/vialectrumx

docker run \
  -v /root/electrumx:/data \
  -e DAEMON_URL=http://rpc:pass@108.61.99.89:5222 \
  -e COIN=Viacoin \
  -e CACHE_MB=1600 \
  -p 50002:50002 \
  lukechilds/electrumx
