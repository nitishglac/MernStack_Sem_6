# Async JavaScript

setTimeout(fn, 1000)        -> run function after delay  
setInterval(fn, 1000)      -> run function repeatedly  

clearTimeout(id)           -> stop timeout  
clearInterval(id)          -> stop interval  

const p = new Promise(fn)  -> create promise  
resolve(data)              -> promise success  
reject(err)                -> promise failure  

p.then(fn)                 -> handle success  
p.catch(fn)                -> handle error  
p.finally(fn)              -> run always  

async function fn() {}     -> create async function  
await promise              -> wait for promise result  

fetch(url)                 -> make http request  
fetch(url).then(res=>res.json()) -> get json data  

try { } catch(e) { }       -> handle errors  
throw new Error("msg")     -> create error  

Promise.all([p1,p2])       -> run promises in parallel  
Promise.race([p1,p2])      -> first completed promise  
Promise.any([p1,p2])       -> first success promise  
Promise.allSettled([p1,p2])-> all promise results  

new Promise((res,rej)=>{}) -> custom async logic  

queueMicrotask(fn)         -> microtask queue  
process.nextTick(fn)       -> next event loop cycle (node)  

callback(err, data)        -> callback pattern  
fs.readFile("a.txt", cb)   -> async file read  

axios.get(url)             -> api request (axios)  

setImmediate(fn)           -> run after I/O cycle (node)  
