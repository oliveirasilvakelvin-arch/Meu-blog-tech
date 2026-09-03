# Meu-blog-tech
const $=s=>document.querySelector(s), $$=s=>document.querySelectorAll(s);
const menu=$("#menu"), links=$("#links"), theme=$("#theme"), search=$("#search"), cards=[...$$(".card")], empty=$("#empty");
menu.onclick=()=>links.classList.toggle("open");
$$(".links a").forEach(a=>a.onclick=()=>links.classList.remove("open"));
theme.onclick=()=>{document.body.classList.toggle("light");theme.textContent=document.body.classList.contains("light")?"☀":"☾";};
let active="Todos";
function apply(){const q=search.value.toLowerCase().trim();let n=0;cards.forEach(c=>{const ok=(active==="Todos"||c.dataset.cat===active)&&(!q||c.dataset.search.includes(q));c.style.display=ok?"block":"none";if(ok)n++});empty.style.display=n?"none":"block";}
$$(".chip").forEach(b=>b.onclick=()=>{$$(".chip").forEach(x=>x.classList.remove("active"));b.classList.add("active");active=b.dataset.filter;apply()});
$$("[data-filter]").forEach(b=>{if(!b.classList.contains("chip"))b.onclick=()=>{active=b.dataset.filter;$$(".chip").forEach(x=>x.classList.toggle("active",x.dataset.filter===active));apply();$("#noticias").scrollIntoView({behavior:"smooth"})}});
search.oninput=apply;
addEventListener("scroll",()=>{const h=document.documentElement;$("#progress").style.width=(scrollY/(h.scrollHeight-innerHeight)*100)+"%"});
