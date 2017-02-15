Updating:
```
ssh gamone.whoi.edu
sudo -u usgs
cd /home/usgs/github/TerriaMap
# edit package.json to use master branch for terriajs
npm stop
killall node
npm install 
gulp sync-terriajs-dependencies
rm -rf node_modules
npm install 
gulp
npm run
```

Deploy a custom branch of terriajs/TerriaMap, here the branch `cdi`
```
sudo su - usgs
cd /home/usgs/github
git clone https://github.com/TerriaJS/TerriaMap.git
cd TerriaMap
git checkout cdi
rm -rf node_modules/terriajs
vi package.json
# verified the line in package.json for terriajs set to the selectWmsStyles branch
#      "terriajs": "git://github.com/TerriaJS/terriajs.git#selectWmsStyles"
npm install
gulp
cd ../terriajs-dive
npm stop
killall node
cd ../TerriaMap
npm start
```