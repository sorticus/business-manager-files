**Skill split instructions.** Load only for a first-use write or rewrite of the board, with all five renderer skills (`trade-business-manager-renderer-1` to `-renderer-5`, in order), by the steps at the top of part 1. This is part 5 of 5: write every line of its fenced `python` block, each line followed by exactly one newline character, to `part-5.py`. It must be 93,205 bytes, SHA-256 `9da207c692cd8693cf4b7c5fa3bb0378270c4266ce17e966f7cfbdca9e948b2d`.

```python
 if sc and sc not in("http","https"):
  for p in(x for x in re.split(r"[.+_-]+",sc)if x):
   if p in _JOB_APP_SLUGS or p in app_slugs or any(p.startswith(x)for x in _JOB_APP_PFXS):
    return True
 if not h:return False
 if any(h==d or h.endswith("."+d)for d in _JOB_APP_DOMAINS)or any(
 h==d or h.endswith("."+d)for d in app_hosts):return True
 for l in h.split("."):
  nl=l.replace("-","")
  if(l in _JOB_APP_SLUGS or l in app_slugs or nl in app_slugs
  or any(l.startswith(x)or nl.startswith(x)for x in _JOB_APP_PFXS)):return True
 return False
def _build_strip_ctx(extra_urls=None,home_app=""):
 ah,asl,ex=set(),set(),set()
 def _at(s):
  for k,tok in _tokenize_urls(s or ""):
   if k=="URL":
    _,h=_url_host_and_scheme(tok)
    if h:_add_app_host(ah,h)
    ex.add(_norm_url_tok(tok))
 _add_app_slugs(asl,home_app);_at(home_app)
 its=[]
 if isinstance(extra_urls,dict):
  ha=(extra_urls.get("home_app")or "").strip()
  _add_app_slugs(asl,ha);_at(ha)
  for k in("home_app_ref","home_app_url"):
   its.extend(tok for kd,tok in _tokenize_urls(extra_urls.get(k)or "")if kd=="URL")
 elif isinstance(extra_urls,str):its.append(extra_urls)
 else:its.extend(extra_urls or())
 for it in its:
  s=(it or "").strip()
  if not s:continue
  if s.startswith("host:"):_add_app_host(ah,s[5:])
  elif s.startswith("app:"):_add_app_slugs(asl,s[4:])
  else:
   for k,tok in _tokenize_urls(s):
    if k=="URL":
     nu=_norm_url_tok(tok);ex.add(nu)
     _,h=_url_host_and_scheme(tok)
     if h and nu.rstrip("/").endswith(h):_add_app_host(ah,h)
 return ah,asl,ex
def _url_matches_exact(tok,exact_urls):
 if not exact_urls:return False
 nu=_norm_url_tok(tok)
 return any(nu==u or nu.startswith((u+"/",u+"?",u+"#"))for u in exact_urls)
def _collapse_wrappers(txt):
 c=txt
 for _ in range(5):
  p=c;c=_MD_SENT_RE.sub(_SENT,c)
  for rx in _Q_SENT_RES+_B_SENT_RES:c=rx.sub(_SENT,c)
  c=_SENT_JSON_MID_RE.sub(", ",_SENT_JSON_LEAD_RE.sub("",
  _SENT_JSON_TRAIL_RE.sub("",_SENT_ADJ_RE.sub(_SENT,c))))
  if c==p:break
 return c
def _clean_sentinel_line(ln):
 if _SENT not in ln:return ln.strip()
 if _SENT_BULLET_RE.match(ln):return ""
 cur=re.sub(r"(^|[.!?][ \t]*)\x00[ \t]*\.(?=[ \t]|$)",r"\1"+_SENT,_SENT_DASH_RE.sub("",ln))
 def _rp(m):
  ls,ts=(m.group(1)or "").strip(),(m.group(2)or "").strip()
  bf,af=cur[:m.start()],cur[m.end():]
  if ls and ts:
   if not bf.strip()or not af.strip():return ""
   if bf.rstrip()[-1]in ".!?":return " "
   return(" "+ls+" ")if ls=="|" else(ls+" ")
  if ls or ts:
   if not bf.strip()or not af.strip():return ""
   return " " if(not bf[-1].isspace()and not af[0].isspace())else ""
  return " " if(bf.strip()and af.strip())else ""
 cur=re.sub(r"[ \t]{2,}"," ",_SENT_LINE_RE.sub(_rp,cur)).strip(" \t")
 return "" if(cur and all(c in ";|, \t" for c in cur))else cur
def _tidy_sentinels(txt):
 ls=(_clean_sentinel_line(l)for l in _collapse_wrappers(txt).splitlines())
 return "\n".join(x for x in ls if x)
def strip_home_notes(raw_notes,extra_urls=None,home_app=""):
 txt=(raw_notes or "").replace("\r\n","\n").replace("\r","\n").replace(_SENT,"")
 if not txt:return ""
 ah,asl,ex=_build_strip_ctx(extra_urls,home_app)
 toks,out,ch=_tokenize_urls(txt),[],False
 for i,(k,tok)in enumerate(toks):
  if k!="URL":out.append(tok);continue
  pt=toks[i-1][1]if(i>0 and toks[i-1][0]=="TEXT")else ""
  if(_is_job_app_url(tok,ah,asl)or _url_matches_exact(tok,ex)
  or _TAIL_HOME_URL_RE.search(pt)):
   out.append(_SENT);ch=True
  else:out.append(tok)
 cur=_collapse_wrappers("".join(out))if ch else "".join(out)
 for rx in(_STRIP_SRC_RE,_STRIP_ID_RE,_STRIP_URL_LBL_RE):
  nc=rx.sub(_SENT,cur)
  if nc!=cur:cur,ch=nc,True
 if not ch:return "\n".join(l.strip()for l in txt.splitlines()if l.strip())
 return _tidy_sentinels(cur)
def _strip_filler_words(s,filler):
 pc=" \t;|,:-()[]<>\"'`"
 def dg(m):
  ws=[w.lower()for w in re.findall(r"[A-Za-z0-9]+",m.group(0))]
  return "" if(not ws or all(w in filler for w in ws))else m.group(0)
 cur=re.sub(r"[ \t]+"," ",re.sub(r"[\(\[<][^)\]>]*[\)\]>]",dg,s)).strip(pc)
 for rx,gi in((r"^([A-Za-z0-9]+)(?:[\s:;,/()\[\]-]+(.*))?$",(1,2)),
 (r"^(.*?)[\s:;,/()\[\]-]+([A-Za-z0-9]+)$",(2,1))):
  while cur and(m:=re.match(rx,cur))and m.group(gi[0]).lower()in filler:
   cur=(m.group(gi[1])or "").strip(pc)
 ws=[w.lower()for w in re.findall(r"[A-Za-z0-9]+",cur)]
 return "" if(not ws or all(w in filler for w in ws))else cur
def clean_home_field(raw,is_ref=False,app_name=""):
 s=(raw or "").replace("\r\n","\n").replace("\r","\n").replace(_SENT,"").strip()
 if not s:return "",[]
 fd_,out,hu=[],[],False
 for k,tok in _tokenize_urls(s):
  if k=="URL":
   if tok not in fd_:fd_.append(tok)
   out.append(_SENT);hu=True
  else:out.append(tok)
 ch,cur=hu,(_collapse_wrappers("".join(out))if hu else "".join(out))
 for rx in(_STRIP_SRC_RE,_STRIP_ID_RE,_STRIP_URL_LBL_RE):
  nc=rx.sub(_SENT,cur)
  if nc!=cur:cur,ch=nc,True
 if not ch:return s,[]
 cur=re.sub(r"[ \t\r\n]+"," ",_tidy_sentinels(cur)).strip(" \t;|,:-()[]<>\"'`")
 if hu:
  fl=set(_REF_FILLER if is_ref else _APP_FILLER)
  if is_ref:
   fl|=_JOB_APP_SLUGS|{nm.strip().lower()for nm in(app_name,app_display(app_name))if nm}
  cur=_strip_filler_words(cur,fl)
 return cur,fd_
def _clean_home_app_parts(job):
 ha,u1=clean_home_field(job.get("home_app"),False)
 hr,u2=clean_home_field(job.get("home_app_ref"),True,ha)
 return ha,hr,u1,u2
def clean_home_app_fields(job):
 ha,hr,u1,u2=_clean_home_app_parts(job)
 return ha,hr,list(dict.fromkeys(u for u in u1+u2 if u))
def _eff_home_ref(ha,hr,vid):
 ak=norm_home_app_key(ha)
 if ak=="simpro" and vid and _SAFE_ID.fullmatch(vid):return vid
 if ak=="jobber" and vid and not hr:hr=vid.rsplit("/",1)[-1]
 return "" if(hr and _UUID_RE.fullmatch(hr))else hr
def home_app_ref_text(job,vid=""):
 ra=(job.get("home_app")or "").strip()
 ha,hr,u1,u2=_clean_home_app_parts(job)
 is_b=ra.lower()=="board" or ha.lower()=="board"
 lbl,hints=app_display(ha),[]
 add=lambda h:hints.append(h)if(h and h not in hints)else None
 if ha and not is_b:add("app:"+ha)
 for u in u1:
  add(u);h=_url_host_and_scheme(u)[1]
  if h:add("host:"+h)
 for u in u2:add(u)
 for k,t in _tokenize_urls((job.get("home_app_url")or "").strip()):
  if k=="URL":add(t)
 if is_b:return "",hints
 v0=vid or stored_home_job_id(job,ha,hr)
 u=bool((hr and _UUID_RE.fullmatch(hr))or(v0 and _UUID_RE.fullmatch(v0)))
 hr=_eff_home_ref(ha,hr,v0)
 if lbl and hr:return f"{lbl} job {hr}",hints
 if lbl and u:
  cn,tt=clean_txt(job.get("client_name")or ""),clean_txt(job.get("title")or "")
  w=f"{cn}'s {tt}" if(cn and tt)else(cn or tt)
  return(f"{lbl} job - {w}" if w else f"{lbl} job"),hints
 return(lbl or(f"Job {hr}" if hr else "")),hints
def _nval_re(kp,vp):
 return re.compile("(?<![A-Za-z0-9_])"+kp+"[ \t]*[:=](?:\\*\\*|__)?[ \t\n]*"
 "(?:[-*][ \t]+)?[<\"'`(\\[\u201c\u2018]?[ \t]*"+vp,re.I)
_NSRC_RE=_nval_re(_SRC_KEY_P,"(owner[-_]approved|owner|connector|sync)(?![A-Za-z0-9_-])")
_NID_RE=_nval_re(_ID_KEY_P,"([A-Za-z0-9_/-]+)(?![A-Za-z0-9_/-])")
def extract_notes_home_urls(rn):
 t=(rn or "").replace("\r\n","\n").replace("\r","\n")
 tk,out=(_tokenize_urls(t)if t else[]),[]
 for i,(k,tok)in enumerate(tk):
  if k=="URL" and i and tk[i-1][0]=="TEXT" and _TAIL_HOME_URL_RE.search(tk[i-1][1]):
   if tok not in out:out.append(tok)
 return out
def extract_notes_home_source(rn):
 m=_NSRC_RE.search((rn or "").replace("\r\n","\n"))
 return norm_home_url_source(m.group(1))if m else ""
def extract_notes_home_job_id(rn):
 m=_NID_RE.search((rn or "").replace("\r\n","\n"))
 return m.group(1).strip()if m else ""
def _simpro_host(v,bare=False):
 s=(v or "").strip()
 if not s or not s.isascii()or "\\" in s or "@" in s or any(
 c.isspace()or ord(c)<32 or ord(c)==127 for c in s):return ""
 lo=s.lower()
 if bare and _SIMPRO_L.fullmatch(lo):return lo+".simprosuite.com"
 if "://" in s:
  p=urlsplit(s)
  h=p.netloc.lower()if(p.scheme.lower()=="https" and p.netloc and ":" not in p.netloc
  and not p.netloc.endswith("."))else ""
 else:h="" if(any(c in s for c in ":/?#")or s.endswith("."))else lo
 return h if _SIMPRO_H.fullmatch(h)else ""
def extract_simpro_hosts(connections=None,settings=None,tenant_host=None):
 hs=set()
 add=lambda v,b=False:hs.add(h)if(h:=_simpro_host(v,b))else None
 for v in([tenant_host]if isinstance(tenant_host,str)else(tenant_host or())):add(v)
 for c in(connections or()):
  if not isinstance(c,dict)or norm_home_app_key(c.get("app"))!="simpro":continue
  for k in("build_host","host","base_url","url"):add(c.get(k),k=="build_host")
  for k,tok in _tokenize_urls(c.get("notes")or ""):
   if k=="URL":add(tok)
 sm=settings if isinstance(settings,dict)else{
 r["key"]:r.get("value","")for r in(settings or())if isinstance(r,dict)and r.get("key")}
 for k in("simpro_host","simpro_url","simpro_build","simpro_build_host",
 "home_app_host","home_app_base_url"):
  if k in sm:add(sm.get(k),k=="simpro_build")
 return hs
def _ev_id(ak,ev,fb=""):
 ev=ev if isinstance(ev,dict)else{}
 if ak=="servicem8":
  return next((u.strip().lower()for u in(ev.get("uuid")or "",ev.get("job_uuid")or "",fb)
  if _UUID_RE.fullmatch(u.strip())),"")
 if ak=="simpro":
  return next((str(v).strip()for v in(ev.get("jobID"),ev.get("simpro_job_id"),
  ev.get("home_app_ref"),fb)if v and _SAFE_ID.fullmatch(str(v).strip())),"")
 return(ev.get("jobberWebUri")or ev.get("web_uri")or ev.get("url")or fb or "").strip()
def stored_home_job_id(j,ha="",hr="",rn=None):
 j=j or{}
 if not ha and not hr:ha,hr,_,_=_clean_home_app_parts(j)
 rn=(j.get("notes")or "")if rn is None else rn
 vid=(j.get("home_app_job_id")or "").strip()or extract_notes_home_job_id(rn)
 return vid or(_ev_id(ak,None,hr)if(ak:=norm_home_app_key(ha))!="jobber" else "")
def validate_home_app_url(raw_url,*,home_app="",home_app_ref="",verified_id="",
tenant_host="",connections=None,settings=None,connector_evidence=None,source=""):
 bad=lambda r:{"valid":False,"url":"","app":"","verified_id":"","reason":r}
 ok=lambda u,a,v:{"valid":True,"url":u,"app":a,"verified_id":v,"reason":""}
 s=raw_url.strip()if isinstance(raw_url,str)else ""
 if not s or not s.isascii():return bad("empty" if not s else "ascii")
 if any(c.isspace()or ord(c)<32 or ord(c)==127 for c in s):return bad("ctrl")
 if "\\" in s or "#" in s:return bad("unsafe")
 if any(x in s.lower()for x in("%00","%5c","%2f","%2e")):return bad("encoded")
 ak=norm_home_app_key(home_app)
 if not ak:return bad("app")
 p=urlsplit(s)
 sc,nl=p.scheme.lower(),p.netloc
 if sc!="https" and not(sc=="com.servicem8" and ak=="servicem8"):return bad("scheme")
 if not nl or "@" in nl or p.username is not None or p.password is not None:
  return bad("userinfo" if nl else "host")
 if ":" in nl:return bad("port")
 if nl[0]=="." or nl[-1]=="." or ".." in nl:return bad("host")
 host=nl.lower()
 if not _HOST_OK.fullmatch(host)or any(x.startswith("xn--")for x in host.split(".")):
  return bad("host")
 rp=p.path
 if not rp.startswith("/")or ";" in rp or "%" in rp:return bad("path")
 segs=rp.split("/")[1:]
 if not segs or any((not g or g in(".","..")or uunquote(g)in("",".","..")
 or any(c in uunquote(g)for c in "/\\\x00;?#"))for g in segs):return bad("path")
 ev=connector_evidence if isinstance(connector_evidence,dict)else{}
 rc=clean_home_field(home_app_ref,is_ref=True,app_name=home_app)[0].strip()
 vid=verified_id.strip()if isinstance(verified_id,str)else ""
 src=norm_home_url_source(source)
 if ak=="servicem8":
  if "?" in s or p.query:return bad("query")
  exp=(vid.lower()if _UUID_RE.fullmatch(vid)else "")if vid else _ev_id(ak,ev,rc)
  if not exp:return bad("id")
  if sc=="com.servicem8":
   if host not in("job","openjob")or len(segs)!=1:return bad("path")
   cand=segs[0]
  else:
   if host!="go.servicem8.com":return bad("host")
   if len(segs)!=2 or segs[0].lower()!="openjob":return bad("path")
   cand=segs[1]
  if not _UUID_RE.fullmatch(cand)or cand.lower()!=exp:return bad("job")
  return ok(f"https://go.servicem8.com/OpenJob/{exp}","ServiceM8",exp)
 if ak=="simpro":
  if host not in extract_simpro_hosts(connections,settings,tenant_host):return bad("host")
  if segs!=["staff","editProject.php"]:return bad("path")
  rq=p.query
  if not rq or any(c in rq for c in "&;?%")or "=" not in rq:return bad("query")
  qk,qv=rq.split("=",1)
  if qk!="jobID" or not _SAFE_ID.fullmatch(qv):return bad("query")
  exp=(vid if _SAFE_ID.fullmatch(vid)else "")if vid else _ev_id(ak,ev,rc)
  if qv!=exp:return bad("job" if exp else "id")
  return ok(f"https://{host}/staff/editProject.php?jobID={qv}","simPRO",qv)
 if src=="owner":return bad("paste")
 if "?" in s or p.query:return bad("query")
 if host not in _JOBBER_H:return bad("host")
 if len(segs)<2 or not all(_SAFE_ID.fullmatch(g)for g in segs):return bad("path")
 if any(g.lower()in _JOBBER_BAD for g in segs):return bad("path")
 if not any(g.lower()in("work_orders","jobs")for g in segs[:-1]):return bad("path")
 cp,eu="/".join(segs),vid or _ev_id(ak,ev)
 if src not in("connector","owner-approved")or not has_jobber_connector(connections):
  return bad("connector")
 if eu:
  if "://" in eu:
   ep=urlsplit(eu)
   if("?" in eu or "#" in eu or ep.scheme.lower()!="https"
   or ep.netloc.lower()!=host or ep.path!="/"+cp):return bad("connector")
  elif eu.lstrip("/")!=cp:return bad("connector")
 return ok(f"https://{host}/{cp}","Jobber",cp)
def resolve_home_app_link(job,*,connections=None,settings=None,
connector_evidence=None):
 j=job or{}
 rn=j.get("notes")or ""
 ha,hr,_,_=_clean_home_app_parts(j)
 ak=norm_home_app_key(ha)
 vid=stored_home_job_id(j,ha,hr,rn)or _ev_id(ak,connector_evidence)
 rt,hints=home_app_ref_text(j,vid=vid)
 nu=extract_notes_home_urls(rn)
 for u in nu:
  if u and u not in hints:hints.append(u)
 if not ha or ha.lower()=="board":return "","",rt,hints
 cu=(j.get("home_app_url")or "").strip()
 cs,ns=norm_home_url_source(j.get("home_app_url_source")),extract_notes_home_source(rn)
 src,th=cs or ns,extract_simpro_hosts(connections,settings)
 kw=dict(home_app=ha,verified_id=vid,tenant_host=th,
 connections=connections,settings=settings)
 cs_list=([(cu,cs or src)]if cu else[])+[(u,ns or src)for u in nu]
 if ak=="servicem8" and not cs_list and _UUID_RE.fullmatch(vid):
  cs_list=[(f"https://go.servicem8.com/OpenJob/{vid.lower()}",src)]
 for c,s0 in cs_list:
  vr=validate_home_app_url(c,source=s0,**kw)
  if vr["valid"]:return vr["url"],f"Open in {vr['app']}",rt,hints
 return "","",rt,hints
def _is_ts_uns(c):
 return("timesheet" in lc(c,"kind")
 or clean_txt(c.get("read_back","")).lower().startswith("unreadable line"))
def _fmt_rcvd(s,tm=True):
 v=str(s or "").strip()
 m=re.match(r"^(\d{4}-\d{2}-\d{2})(?:[T ](\d{1,2}):(\d{2}))?",v)
 if not m:return clean_txt(v)
 try:d=dt.date.fromisoformat(m.group(1))
 except ValueError:return clean_txt(v)
 ds=fds(d)
 if not(tm and m.group(2)):return ds
 hr=int(m.group(2))
 return f"{ds}, {hr%12 or 12}:{m.group(3)} {'am' if hr<12 else 'pm'}"
def _src_lbl(c):
 og=clean_txt(c.get("original",""))
 if og and not re.search(r"^(?:drive/inbox/|unsorted/|/tmp/)|\bCAP-\d+\b",og,re.I):return og
 src,ds=lc(c,"source"),_fmt_rcvd(c.get("received",""),False)
 n=("your voice note" if src=="voice" else("the photo you sent" if src=="file" else
 ("the synced timesheet" if src=="connected app" else "your message")))
 return(f"{n} {ds}" if n.endswith("sent")else f"{n} ({ds})")if ds else n
def _uns_bd_row(c):
 cid=c.get("capture_id","")
 if _is_ts_uns(c):
  dt_s=_fmt_rcvd(c.get("received",""))
  rb=clean_txt(c.get("read_back","")or "Unreadable line")
  wk="week check" in lc(c,"kind")or "same as last week" in rb.lower()
  rb_s=rb.split(" | ",1)[0]if wk else rb
  return{"id":cid,"label":f"{'Timesheet' if wk else 'Timesheet line'} | {_src_lbl(c)}",
  "detail":(f"Sent {dt_s} | {rb_s}" if dt_s else rb_s)}
 return{"id":cid,"label":f"{cid} | {c.get('kind','file')} | "
 f"{c.get('original')or c.get('read_back')or 'Unsorted item'}",
 "detail":f"Received {c.get('received','')} | "
 f"{clean_txt(c.get('read_back','')or 'Not filed to a job')}"}
def _add_uns_time(uns_c,all_jm,act,items,by_job,bd_rows):
 for c in uns_c:
  if not _is_ts_uns(c):continue
  rb,cid,og=clean_txt(c.get("read_back","")),c.get("capture_id")or "",_src_lbl(c)
  jids=[x.strip()for x in re.split(r"[,;]",c.get("job_id")or "")if x.strip()in all_jm]
  if "week check" in lc(c,"kind")or "same as last week" in rb.lower():
   tp,qp=rb.split(" | ",1)if " | " in rb else(rb,"")
   ds=_fmt_rcvd(c.get("received",""),False)
   t=tp or f"Timesheet from {ds}: same as last week's, or next week's?"
   d=qp or f"Held in Unsorted from {og} until you say which week it is for."
   s='Say "same sheet" or "next week\'s"'
   it={"id":cid,"jobId":jids[0]if jids else "","title":t,"detail":d,"say":s}
   items.append(it);bd_rows.append({"id":cid,"label":t,"detail":s})
   for jj in jids:by_job.setdefault(jj,[]).append(it)
   continue
  raw=re.sub(r"^unreadable line(?:\s+from\s+[^:]+)?:\s*","",rb,flags=re.I).strip()
  jobj=all_jm.get(jids[0])if jids else None
  if not jobj and raw:
   rl=raw.lower()
   hs=[j for j in act if(j.get("client_name")or "").strip()and len(
   j["client_name"].split()[0])>=3 and re.search(
   r"\b"+re.escape(j["client_name"].split()[0].lower())+r"(?:'s|s)?\b",rl)]
   if len(hs)==1:jobj,jids=hs[0],[hs[0]["job_id"]]
  t=f"Unreadable line in {og}"+(f" ({_jshort(jobj)})" if jobj else "")
  d=f'Could not read "{raw}" - held in Unsorted.' if raw else "Unreadable line in Unsorted."
  s=f'Say who worked, day and hours for "{raw}"' if raw else f"Say the details for {og}"
  it={"id":cid,"jobId":jids[0]if jobj else "","title":t,"detail":d,"say":s}
  items.append(it);bd_rows.append({"id":cid,"label":t,"detail":s})
  if jobj:by_job.setdefault(jids[0],[]).append(it)
def _ft(v):
 m=_hm(v)
 if m is None:return clean_txt(v)
 hr,mn=divmod(m%1440,60)
 ap,h12=("am" if hr<12 else "pm"),(hr%12 or 12)
 return f"{h12}:{mn:02d} {ap}" if mn else f"{h12} {ap}"
def _lo(r):return bool(r["costPartial"]and r["labourCost"]and not r["receiptsCost"])
def _cost_ln(rec,tsfx):
 """A job's cost lines on the text and HTML boards: (label, amount, suffix, ref)."""
 al=("Cost mismatch (summed)" if rec["costMismatch"]
 else("Recorded so far" if rec["costPartial"]else "Actual cost"))
 sx=(f" (saved total {fms(rec['typedActualCost'])} disagrees)" if rec["costMismatch"]
 else(f" (missing: {', '.join(rec['costMissing'])})" if rec["costPartial"]else ""))
 return[(lbl,fms(rec[fk]),("" if bk=="labour_cost" or(bk=="actual_cost" and _lo(rec))else tsfx)
 +(sx if bk=="actual_cost" else ""),rec["refs"][bk])for fk,bk,lbl in(("quoted","quoted","Quoted"),
 ("estCost","est_cost","Est cost"),("receiptsCost","receipts_cost","Receipts"),
 ("labourCost","labour_cost","Labour cost"),("actualCost","actual_cost",al))
 if rec[fk]and bk in rec["refs"]]
def _jshort(j):
 if not j:return ""
 cf=(j.get("client_name")or "").strip().split()
 st=short_title(j.get("title")or j.get("job_id")or "").split(",")[0].strip().lower()
 return f"{cf[0]}'s {st}" if(cf and st)else(j.get("title")or j.get("job_id")or "")
def _derel(s,dl):
 if not s or not dl:return s
 return re.sub(r"\bon\s+on\b","on",
 re.sub(r"\b(?:today|yesterday|tomorrow)\b",f"on {dl}",s,flags=re.I),flags=re.I)
def _hm(v):
 m=re.match(r"^(\d{1,2}):(\d{2})(?:\s*(am|pm))?$",str(v or "").strip(),re.I)
 if not m:return None
 h,mn,ap=int(m.group(1)),int(m.group(2)),(m.group(3)or "").lower()
 if ap:
  if h<1 or h>12 or mn>59:return None
  h=0 if(ap=="am" and h==12)else(h+12 if(ap=="pm" and h<12)else h)
 elif h>24 or mn>59 or(h==24 and mn>0):return None
 return h*60+mn
def _p_kv(txt):
 out={}
 for seg in re.split(r"[;\n|]+",str(txt or "")):
  for sep in(":","="):
   if sep in seg:
    k,v=seg.split(sep,1)
    out[k.strip().lower().replace(" ","_")]=v.strip()
    break
 return out
def _clean_ms_note(txt):
 ps=[]
 for raw in re.split(r"\s*;\s*",str(txt or "").strip()):
  seg=raw.strip()
  if not seg:continue
  lw=seg.lower()
  if lw.startswith("capture:")or lw.startswith("evidence:"):continue
  seg=re.sub(r"\b(20\d{2}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12]\d|3[01]))\b",
  lambda m:fds(pd(m.group(1)))or m.group(1),seg)
  seg=re.sub(r"\bowed\s+(20\d{2}-(?:0[1-9]|1[0-2]))\b",
  lambda m:f"for {per_lbl(m.group(1))}",seg,flags=re.I)
  ps.append(seg)
 return ", ".join(ps)
def _is_stated_oh(r):
 return lc(r,"basis")=="stated" or "not paid" in lc(r,"note")
def _bill_due(r,yr):
 """A stated bill's due date: its note's 'due YYYY-MM-DD' (v440j record_bill_due), else an older
 row's 'due 31 Mar' in its name or note (the year of its period)."""
 m=re.search(r"(?:^|;\s*)due (20\d\d-\d\d-\d\d)(?=\s*(?:;|$))",r.get("note")or "")
 if m:return pd(m.group(1))
 p=r.get("period")or "";y=int(p[:4])if re.match(r"20\d\d-",p)else yr
 for x in(r.get("ref"),r.get("note")):
  m=re.search(r"\bdue\s+(\d{1,2})\s+([A-Za-z]{3})[a-z]*(?:\s+(20\d\d))?",x or "",re.I)
  if m:
   try:return dt.datetime.strptime(f"{m.group(1)} {m.group(2).title()} {m.group(3)or y}",
   "%d %b %Y").date()
   except ValueError:pass
 return None
def _collect_snap_periods(ms_rows,sm,rev_all,rec_all,ts_all,sel_per):
 mapp_l=(sm.get("money_app")or "none").strip().lower()
 has_app=mapp_l not in("","none")
 pers=[]
 def add_p(p):
  p=(p or "").strip()
  if p and re.match(r"^20\d{2}-(?:0[1-9]|1[0-2])$",p)and p not in pers:pers.append(p)
 for r in ms_rows:
  if lc(r,"kind")=="last_good_check":continue
  if has_app:
   if lc(r,"source")=="money_app":add_p(r.get("period"))
  elif not _is_stated_oh(r):
   add_p(r.get("period"))
 for r in rev_all:add_p(r.get("per"))
 for r in rec_all:add_p(r.get("per"))
 for trw in ts_all:
  if lc(trw,"status")=="counted":
   d=pd(trw.get("work_date"))
   if d:add_p(d.strftime("%Y-%m"))
 add_p(sel_per)
 pers.sort()
 return pers
# Pre-work deposits held and missing-receipt partial profit markers.
PRE_WORK={"lead","quote","quoted","accepted","deposit","scheduled","booked"}
HELD_LBL="Deposit held (job not started)"
_is_held=lambda pf:str((pf or{}).get("label")or "").startswith(HELD_LBL)
_is_rmiss=lambda pf:str((pf or{}).get("label")or "").startswith(RMISS_LBL)
GROUP_BD={"m:bill":"bills:all","i:wo":"wo:all"}
RMISS_LBL="Profit not final: receipts missing"
def _not_started(j,as_of):
 if(j.get("finished_on")or "").strip()or lc(j,"stage_key")not in PRE_WORK:return False
 sd=pd(j.get("start_date"))
 return not(sd and as_of and sd<as_of)
def _job_profit_calc(jid,job,revs,recs,unconf,ts_rows,pmap,gst_on,per="",has_rec=True,
split_err=None,not_started=False,rmiss=False):
 rv_all=[r for r in revs if r["jid"]==jid and(not per or r["per"]==per)]
 rv_l=[r for r in rv_all if not r.get("bad")]
 bad_rv=[r for r in rv_all if r.get("bad")]
 rc_l=[r for r in recs if r["jid"]==jid and(not per or r["per"]==per)]
 seen_t,ts_l=set(),[]
 for tr in ts_rows:
  if lc(tr,"status")!="counted":continue
  tid=tr.get("time_id","")
  if tid and tid in seen_t:continue
  if tid:seen_t.add(tid)
  wd=tr.get("work_date","")
  if per and(not pd(wd)or pd(wd).strftime("%Y-%m")!=per):continue
  ts_l.append(tr)
 lsrc=(job.get("labour_cost_source")or "").strip().lower()
 lump=dec(job.get("labour_cost_inc_gst"))or D(0)
 use_lump=(lsrc in("owner said","lump","approved lump")and lump>0)and(
 not ts_l or lsrc=="approved lump")
 lab,oh,och,uch,ucn,lab_pos=D(0),D(0),D(0),D(0),[],[]
 if ts_l and not use_lump:
  for tr in ts_l:
   pid=tr.get("person_id","")
   pr=pmap.get(pid,{})
   rl=(pr.get("role")or("owner" if pid.lower()in("owner","me","you")else
   "crew")).lower()
   pnm=pr.get("name")or("You" if rl=="owner" else pid or "Crew")
   hr=dec(tr.get("hours"))or D(0)
   rt=dec(tr.get("rate"))if tr.get("rate")else(
   dec(pr.get("default_rate"))if pr.get("default_rate")else None)
   am=dec(tr.get("amount"))if tr.get("amount")else(
   (hr*rt).quantize(D("0.01"))if rt is not None else None)
   if rl=="owner":
    oh+=hr
    if am is not None and(am>0 or(rt is not None and rt>0)):
     och+=hr;lab+=am
    else:am=D(0)
   else:
    if am is not None and(rt is not None or tr.get("amount")):lab+=am
    else:
     am=D(0);uch+=hr
     if pnm not in ucn:ucn.append(pnm)
   if am and am!=0:
    wds=fds(pd(tr.get("work_date","")))or tr.get("work_date","")
    hrs_s=fmt_hrs(hr)
    det=" | ".join(x for x in(wds,hrs_s,_ot_lbl(min(_ot_of(tr)[0],hr)))if x)
    lab_pos.append({"id":tr.get("time_id",""),"label":f"Labour: {pnm}",
    "detail":det,"amount":ms(am)})
 elif use_lump:
  ld=job.get("finished_on")or ""
  if(not per)or(pd(ld)and pd(ld).strftime("%Y-%m")==per):
   lab=lump
   lds=fds(pd(ld))if pd(ld)else "Owner figure"
   lab_pos.append({"id":"lump","label":"Labour (approved lump)",
   "detail":lds,"amount":ms(lump)})
  for tr in ts_l:
   pr=pmap.get(tr.get("person_id",""),{})
   if(pr.get("role")or "").lower()=="owner":oh+=dec(tr.get("hours"))or D(0)
 se_l=[sup for sup,sp in(split_err.get(jid,[])if split_err else[])if(not per)or(not sp)or sp==per]
 rec_tot=sum((r["amt"]for r in rc_l),D(0))
 fb_rec=D(0)
 fb_tp=False
 if(not per)and(not has_rec)and(not rc_l)and(not se_l)and job.get("costs_inc_gst"):
  fb_rec=dec(job.get("costs_inc_gst"))or D(0)
  if fb_rec>0:
   rec_tot=fb_rec;fb_tp=gst_on
 rev_tot=sum((r["amt"]for r in rv_l),D(0))
 if not(rv_l or rc_l or fb_rec or lab or oh>0 or uch>0 or se_l):return None,[],[],[],[]
 prof=rev_tot-rec_tot-lab
 t_unk=any(r.get("tunk")for r in rv_l)
 held=bool(not_started and rev_tot>0 and not(rc_l or fb_rec or lab or oh>0 or uch>0 or se_l))
 rmiss=bool(rmiss and not held)
 prs=["receipts missing"]if rmiss else[]
 if bad_rv:prs.append("invoice total unverified")
 if t_unk:prs.append("invoice tax treatment unknown")
 if any(r["tp"]for r in rc_l)or fb_tp:prs.append("receipt GST not recorded")
 for sup in dict.fromkeys(se_l):prs.append(f"Profit not final: {sup} docket split not settled")
 if(not se_l)and any(r["mm"]for r in rc_l):
  prs.append("Profit not final: supplier docket split not settled")
 if unconf.get(jid):prs.append("receipt date to confirm")
 if uch>0:prs.append(f"Profit not final: {', '.join(ucn)} ({fmt_hrs(uch)}) unpriced")
 part,bot=bool(prs),(oh>0 and och==0)
 rev_unv=bool(bad_rv and not rv_l)
 mpct=int((prof*D(100)/rev_tot).quantize(D("1")))if(
 rev_tot>0 and not bad_rv and not held and not rmiss)else None
 nts=[]
 if held:nts.append("A deposit held on a job not started: not profit until work starts or costs "
 "are recorded.")
 if bot:nts.append(f"Before your own time ({fmt_hrs(oh)} owner hours).")
 if part:nts.append("Recorded so far: "+"; ".join(prs)+".")
 tns={r["tn"]for r in rv_l if r.get("tn")}
 mix_t=len(tns)>1 or t_unk
 tmap={"ex GST":"ex GST","no GST":"No GST charged","GST-free":"GST-free","unknown":"tax unknown"}
 inc_rows=[]
 for r in rv_l:
  dts=fds(pd(r["dt"]))or r["dt"]
  tl=tmap.get(r.get("tn",""),"")if(mix_t or r.get("tn")=="no GST")else ""
  det=" | ".join(x for x in(dts,tl)if x)
  inc_rows.append({"id":r["id"],
  "label":f"{'Credit' if r['cr']else 'Invoice'} {r.get('tag')or r['id']}",
  "detail":det,"amount":ms(r["amt"])})
 rec_rows=[]
 for r in rc_l:
  dts=fds(pd(r["dt"]))or r["dt"]
  rec_rows.append({"id":r["id"],"label":r["sup"],"detail":dts,"amount":ms(r["amt"])})
 if fb_rec>0:
  rec_rows.append({"id":"receipts","label":"Recorded receipts cost",
  "detail":"From Jobs tab","amount":ms(fb_rec)})
 prof_rows=(list(inc_rows)
 +[{**x,"amount":ms(-dec(x["amount"]))}for x in rec_rows]
 +[{**x,"amount":ms(-dec(x["amount"]))}for x in lab_pos])
 tb=(("mixed tax, partial" if len(tns)>1 else "tax unknown")if t_unk else(
 "no GST" if tns=={"no GST"}else(
 "mixed tax" if len(tns)>1 else("ex GST" if gst_on else "no GST"))))
 base_lbl=HELD_LBL if held else(RMISS_LBL if rmiss else("Recorded so far" if part else "Profit"))
 lbl=f"{base_lbl} (before your own time)" if bot else base_lbl
 quals=(["before your own time"]if bot else[])+[tb]
 if part and "partial" not in tb:quals.append("partial")
 hdg=f"{base_lbl} ({', '.join(quals)})"
 return{
 "revenue":ms(rev_tot),"revUnverified":rev_unv,
 "unvInvIds":[r.get("tag")or r["id"]for r in bad_rv],
 "receipts":ms(rec_tot),"labour":ms(lab),
 "directCost":ms(rec_tot+lab),"profit":ms(prof),"marginPct":mpct,
 "partial":part,"gstEstimated":False,"taxUnknown":t_unk,"partialReasons":prs,
 "beforeOwnTime":bot,"ownerHours":ms(oh),"label":lbl,"heading":hdg,"taxBasis":tb,"notes":nts,
 },inc_rows,rec_rows,lab_pos,prof_rows
def _build_money_snap(ms_rows,sm,conns,vpays,invs,recs,ts_all,pmap,all_jm,pers,
sel_per,ref_at,gst_on,tr,bds,border,abp=None,ibr=None):
 mapp_raw=(sm.get("money_app")or "none").strip()
 mapp_l=mapp_raw.lower()
 app_nm="" if mapp_l in("","none")else{"xero":"Xero","myob":"MYOB",
 "quickbooks":"QuickBooks"}.get(mapp_l,app_display(mapp_raw))
 al=app_nm.lower()
 con_unav=bool(al)and any(al in lc(c,"app")and any(w in lc(c,"notes")for w in(
 "no_pnl","pnl_unavailable","no p&l","invoices and payments only"))for c in conns)
 last_ts=""
 if al:
  cts=[r["as_of"].strip()for r in ms_rows
  if lc(r,"source")=="money_app" and lc(r,"kind")!="last_good_check"
  and(r.get("as_of")or "").strip()]
  cts+=[c["last_checked"].strip()for c in conns
  if al in lc(c,"app")and(c.get("last_checked")or "").strip()]
  if cts:
   cts.sort();ld,ltm=parse_dt_val(cts[-1])
   last_ts=(f"{fd(ld)}, {ltm}" if ld and ltm else(fd(ld)or cts[-1]))
 tb_lbl="ex GST" if gst_on else "no GST"
 inv_m={i.get("invoice_id",""):i for i in invs if i.get("invoice_id")}
 jtitle=lambda jid:(all_jm.get(jid,{}).get("title")or(f"Job {jid}" if jid else "")).strip()
 p_objs=[]
 for per in pers:
  pl=per_lbl(per)
  ft=(f"Your accounts stay in {app_nm}. Not a BAS." if app_nm
  else "Partial working view from your Sheet. Not a BAS.")
  t_unk,inc_tns=False,set()
  p_tb=tb_lbl
  if app_nm:
   ar=[r for r in ms_rows if r.get("period")==per and lc(r,"source")=="money_app"
   and lc(r,"kind")!="last_good_check"]
   unav_m=con_unav or any("pnl unavailable" in(r.get("note")or "").lower()
   or "p&l unavailable" in(r.get("note")or "").lower()
   or "p&l unavailable" in(r.get("report_ref")or "").lower()for r in ar)
   data_r=[r for r in ar if lc(r,"kind")in("income","job_cost","overhead","left")
   and "p&l unavailable" not in(r.get("report_ref")or "").lower()]
   if not data_r:
    nr_msg="" if unav_m else(
    f"Not read yet for {pl}. Last read from {app_nm}: {last_ts}." if last_ts
    else f"Not read yet for {pl}. No {app_nm} P&L read yet.")
    p_objs.append({"period":per,"periodLabel":pl,"source":"money_app",
    "sourceLabel":app_nm,"appName":app_nm,"basis":"","taxBasis":tb_lbl,
    "gstEstimated":False,"asOf":ref_at if unav_m else(last_ts or ref_at),"reportRef":"",
    "status":"unverified","unavailable":unav_m,"hasPrior":False,
    "unavailableMessage":f"P&L unavailable from {app_nm}." if unav_m else "",
    "notReadYet":not unav_m,"notReadMessage":nr_msg,"lastReadAt":last_ts,
    "income":"0.00","directCosts":"0.00","grossProfit":"0.00",
    "overheads":"0.00","left":"0.00","isLoss":False,"shortfall":"0.00",
    "incomeLines":[],"directCostLines":[],"overheadLines":[],
    "bIds":{},"refs":{},"footerNote":ft})
    continue
   il,dl,ol,lr_v,sts=[],[],[],None,set()
   bas,aof,rref="","",""
   for r in data_r:
    k,a=lc(r,"kind"),dec(r.get("amount"))or D(0)
    if r.get("status"):sts.add(lc(r,"status"))
    if not bas and r.get("basis"):bas=lc(r,"basis")
    if not aof and r.get("as_of"):aof=r["as_of"]
    if not rref and r.get("report_ref"):rref=r["report_ref"]
    it={"id":r.get("line_id",""),"ref":r.get("ref")or k,
    "note":_clean_ms_note(r.get("note","")),"amount":ms(a)}
    if k=="income":il.append(it)
    elif k=="job_cost":dl.append(it)
    elif k=="overhead":ol.append(it)
    elif k=="left":lr_v=a
   inc=sum((dec(x["amount"])for x in il),D(0))
   dc=sum((dec(x["amount"])for x in dl),D(0))
   gp=inc-dc
   oh=sum((dec(x["amount"])for x in ol),D(0))
   lf=gp-oh
   if lr_v is not None and lr_v!=lf:sts.add("unverified")
   st_f="unverified" if(unav_m or "unverified" in sts)else(
   "partial" if "partial" in sts else "verified")
   src,slbl="money_app",app_nm
   aof_d,aof_tm=parse_dt_val(aof)
   aof=(f"{fd(aof_d)}, {aof_tm}" if(aof_d and aof_tm)else(fd(aof_d)or aof or ref_at))
   bas=bas or "accrual"
   unav_f,hp_f=unav_m,bool(data_r)
   unav_msg=f"P&L unavailable from {app_nm}." if unav_m else ""
  else:
   il,dl,ol=[],[],[]
   for pidx,p,pr,a,iid in vpays:
    if not pr or pr.strftime("%Y-%m")!=per:continue
    if lc(p,"kind")in("credit","credit_note"):continue
    if "unmatched" in lc(p,"notes"):continue
    is_rf=lc(p,"kind")=="refund" or a<0
    if(not is_rf)and iid and iid not in inv_m:continue
    raw_a=abs(a)
    pid=p.get("payment_id")or f"P-{pidx+1}"
    als=(abp or{}).get(pid,[])
    prid=_pay_rid(p)
    iv=(ibr[prid.upper()][1]if(prid and ibr and prid.upper()in ibr)
    else(inv_m[iid]if iid in inv_m else None))
    if iv is not None:
     itot=dec(iv.get("total_inc_gst"))or D(0)
     iex,_ef,itn=_inv_ex(iv,tr,gst_on)
     if itn:inc_tns.add(itn)
     if itn=="unknown":t_unk=True
     ex_a=(raw_a*iex/itot).quantize(D("0.01"))if itot>0 else raw_a
    else:
     ex_a=raw_a
     t_unk=True
     inc_tns.add("unknown")
    ca=-ex_a if is_rf else ex_a
    itg=(", ".join(dict.fromkeys(
    _inv_tag(ibr[r.upper()][1])if(r and ibr and r.upper()in ibr)else(al.get("invoice_id")or "")
    for al in als for r in[(al.get("invoice_row_id")or "").strip()]if r or al.get("invoice_id")))
    if als else(_inv_tag(iv)if iv else iid))
    lbl_p=(f"Cash refund ({itg})" if itg else "Cash refund")if is_rf else(
    f"Payment for {itg}" if itg else "Customer payment")
    det_p=f"{'Refunded' if is_rf else 'Received'} {fds(pr)}"
    il.append({"id":pid,"ref":lbl_p,"note":det_p,"amount":ms(ca)})
   for r in recs:
    if r["per"]==per:
     dts=fds(pd(r["dt"]))or r["dt"]
     jtl=jtitle(r["jid"])
     det_r=" | ".join(x for x in(jtl,dts)if x)
     dl.append({"id":r["id"],"ref":r["sup"],"note":det_r,"amount":ms(r["amt"])})
   seen_t=set()
   for trw in ts_all:
    if lc(trw,"status")!="counted":continue
    wd=trw.get("work_date","")
    if not pd(wd)or pd(wd).strftime("%Y-%m")!=per:continue
    tid=trw.get("time_id","")
    if tid and tid in seen_t:continue
    if tid:seen_t.add(tid)
    pr_o=pmap.get(trw.get("person_id",""),{})
    hr=dec(trw.get("hours"))or D(0)
    rt=dec(trw.get("rate"))if trw.get("rate")else(
    dec(pr_o.get("default_rate"))if pr_o.get("default_rate")else None)
    am=dec(trw.get("amount"))if trw.get("amount")else(
    (hr*rt).quantize(D("0.01"))if rt is not None else D(0))
    if am and am>0:
     pnm=pr_o.get("name")or trw.get("person_id")or "Crew"
     dts=fds(pd(wd))or wd
     jtl=jtitle(trw.get("job_id",""))
     det_t=" | ".join(x for x in(jtl,dts,_ot_lbl(min(_ot_of(trw)[0],hr)))if x)
     dl.append({"id":tid or "ts","ref":f"Labour: {pnm}","note":det_t,"amount":ms(am)})
   seen_oh=set()
   for r in ms_rows:
    if r.get("period")!=per or lc(r,"source")!="sheet" or lc(r,"kind")!="overhead":
     continue
    if _is_stated_oh(r):continue
    lid=r.get("line_id","")
    if lid and lid in seen_oh:continue
    if lid:seen_oh.add(lid)
    ol.append({"id":lid,"ref":r.get("ref")or "Overhead",
    "note":_clean_ms_note(r.get("note")or "owner-told"),
    "amount":ms(dec(r.get("amount"))or D(0))})
   inc=sum((dec(x["amount"])for x in il),D(0))
   dc=sum((dec(x["amount"])for x in dl),D(0))
   gp=inc-dc
   oh=sum((dec(x["amount"])for x in ol),D(0))
   lf=gp-oh
   if t_unk:p_tb="mixed tax, partial" if len(inc_tns)>1 else "tax unknown"
   elif inc_tns=={"no GST"}:p_tb="no GST"
   elif len(inc_tns)>1:p_tb="mixed tax"
   st_f,src,slbl="partial","sheet","Sheet (partial, owner-told overheads)"
   bas,aof,rref="cash",ref_at,""
   unav_f,hp_f,unav_msg=False,False,""
  is_loss=lf<0
  sf=abs(lf)if is_loss else D(0)
  win=(f"{pl} ({p_tb}) | {slbl} | {bas} basis"
  +(f" | {rref}" if rref else "")+f" | As of {aof}")
  nt_ps=[]
  if t_unk:nt_ps.append("Invoice tax treatment unknown on one or more records (partial).")
  if st_f=="unverified":nt_ps.append("Unverified - last saved figures shown.")
  nt_ps.append(ft)
  nt=" ".join(nt_ps)
  pb,prf={},{}
  r1=add_bd(bds,border,f"pnl:{per}:inc","money",f"{pl} income ({p_tb})",
  fm(inc),ms(inc),
  [{"id":x["id"],"label":x["ref"],"detail":x["note"],"amount":x["amount"]}
  for x in il],f"Total income: {fm(inc)}",window=win,note=nt)
  r2=add_bd(bds,border,f"pnl:{per}:dc","money",f"{pl} direct costs ({p_tb})",fm(dc),
  ms(dc),[{"id":x["id"],"label":x["ref"],"detail":x["note"],"amount":x["amount"]}
  for x in dl],f"Total direct costs: {fm(dc)}",window=win,note=nt)
  gp_r=([{"id":x["id"],"label":f"Income: {x['ref']}","detail":x["note"],
  "amount":x["amount"]}for x in il]
  +[{"id":x["id"],"label":f"Direct cost: {x['ref']}","detail":x["note"],
  "amount":ms(-dec(x["amount"]))}for x in dl])
  r3=add_bd(bds,border,f"pnl:{per}:gp","money",f"{pl} business gross profit ({p_tb})",
  fm(gp),ms(gp),gp_r,f"Business gross profit: {fm(gp)}",window=win,note=nt)
  r4=add_bd(bds,border,f"pnl:{per}:oh","money",f"{pl} overheads ({p_tb})",
  fm(oh),ms(oh),
  [{"id":x["id"],"label":x["ref"],"detail":x["note"],"amount":x["amount"]}
  for x in ol],f"Total overheads: {fm(oh)}",window=win,note=nt)
  for oi,x in enumerate(ol,1):
   obid=f"pnl:{per}:oh:{oi}"
   oref=add_bd(bds,border,obid,"money",f"{pl} overhead: {x['ref']} ({p_tb})",
   fm(dec(x["amount"])),x["amount"],
   [{"id":x["id"],"label":x["ref"],"detail":x["note"],"amount":x["amount"]}],
   f"{x['ref']}: {fm(dec(x['amount']))}",window=win,note=nt)
   x["breakdownId"],x["refNum"]=obid,oref
  gp_det=rref or f"{pl} ({bas} basis)"
  lf_r=([{"id":"gp","label":"Business gross profit","detail":gp_det,"amount":ms(gp)}]
  +[{"id":x["id"],"label":f"Overhead: {x['ref']}","detail":x["note"],
  "amount":ms(-dec(x["amount"]))}for x in ol])
  r5=add_bd(bds,border,f"pnl:{per}:left","money",f"{pl} net result ({p_tb})",
  fm(lf),ms(lf),lf_r,
  f"Left: {fm(lf)}"+(f" (shortfall {fm(sf)})" if is_loss else ""),window=win,note=nt)
  pb.update({"income":f"pnl:{per}:inc","directCosts":f"pnl:{per}:dc",
  "grossProfit":f"pnl:{per}:gp","overheads":f"pnl:{per}:oh","left":f"pnl:{per}:left"})
  prf.update({"income":r1,"directCosts":r2,"grossProfit":r3,"overheads":r4,"left":r5})
  if is_loss:
   sf_r=([{"id":x["id"],"label":f"Overhead: {x['ref']}","detail":x["note"],
   "amount":x["amount"]}for x in ol]
   +[{"id":"gp","label":"Less business gross profit","detail":gp_det,
   "amount":ms(-gp)}])
   r6=add_bd(bds,border,f"pnl:{per}:sf","money",f"{pl} shortfall ({p_tb})",fm(sf),
   ms(sf),sf_r,f"Shortfall: {fm(sf)}",window=win,note=nt)
   pb["shortfall"],prf["shortfall"]=f"pnl:{per}:sf",r6
  p_objs.append({"period":per,"periodLabel":pl,"source":src,"sourceLabel":slbl,
  "appName":app_nm,"basis":bas,"taxBasis":p_tb,"gstEstimated":False,"taxUnknown":t_unk,
  "asOf":aof,"reportRef":rref,"status":st_f,"unavailable":unav_f,"hasPrior":hp_f,
  "unavailableMessage":unav_msg,"notReadYet":False,"notReadMessage":"","lastReadAt":"",
  "income":ms(inc),"directCosts":ms(dc),"grossProfit":ms(gp),
  "overheads":ms(oh),"left":ms(lf),"isLoss":is_loss,"shortfall":ms(sf),
  "incomeLines":il,"directCostLines":dl,"overheadLines":ol,
  "bIds":pb,"refs":prf,"footerNote":ft})
 return{"selectedPeriod":sel_per,"periods":p_objs}
def _c_fin_stb(j,ql,sl,it,dfa,hfin,hpg,hdp,dn,gon,tr,as_of):
 qd=dec(j.get("quoted_inc_gst"))
 acc=next((q for q in reversed(ql)if q.get("isAccepted")),None)
 hv=any(ln.get("isVariation")for q in ql for ln in q.get("lines",[]))
 if acc and acc.get("total")and dec(acc["total"])is not None:
  bs,bv,ov=dec(acc["total"]),{},[]
  for i,ln in enumerate(acc.get("lines",[])):
   if not ln.get("isVariation"):continue
   m=re.search(r"\b(VAR-[A-Za-z0-9_-]+|V-\d+)\b",
   ln.get("basedOn","")+" "+ln.get("item",""),re.I)
   vid=(ln.get("varId")or(m.group(1).upper()if m else f"L{ln.get('line')or i}")).upper()
   a=dec(ln.get("total"))
   if a is None:continue
   tl=(ln.get("basedOn","")+" "+ln.get("assumed","")).lower()
   if gon and "inc gst" not in tl and "no gst" not in tl:
    a=(a*(D(100)+tr)/D(100)).quantize(D("0.01"))
   vh=bool(ln.get("varAgreed")and _c_vheld(ln,j,dn,as_of))
   hn=_c_vhnote(ln,j,as_of)if vh else ""
   ln["varHeld"],ln["varHoldNote"]=vh,hn
   st=2 if(ln.get("varAgreed")and not vh)else(1 if ln.get("varAgreed")else 0)
   if vid not in bv:ov.append(vid);bv[vid]=(st,a,ln.get("item")or vid,vid,hn)
   elif st>bv[vid][0]:bv[vid]=(st,a,ln.get("item")or vid,vid,hn)
  bvs=[bv[k]for k in ov if bv[k][0]==2]
  avs=[bv[k]for k in ov if bv[k][0]>=1]
  hvx=[{"id":x[3],"label":f"{x[2]} ({x[4]})","detail":"Not yet in still to bill",
  "amount":ms(x[1])}for x in avs if x[0]==1]
  ag=bs+sum((x[1]for x in avs),D(0))if avs else None
  ar=([{"id":acc["id"],"label":f"{acc['id']} accepted quote","amount":ms(bs)}]
  +[{"id":x[3],"label":f"{x[2]} ({x[4]or 'agreed variation'})","amount":ms(x[1])}
  for x in avs])if avs else[]
  bt=bs+sum((x[1]for x in bvs),D(0))
  qref=qd or ag or bs
  sg=[(r[0],r[1])for r in sl if not is_credit(r[0])and(
  not is_final(r[0],r[2],qref)or r[2]>0
  or(r[0].get("status")or "").strip().lower()=="paid")]
  sn=sum((t for _,t in sg),D(0))
  huk=any(_c_uk(r[0],r[2],qref)for r in sl)
  if(not hfin)and(hpg or hdp or dn or dfa>0 or huk):
   stb=max(D(0),bt-sn)
   rs=([{"id":acc["id"],"label":f"{acc['id']} accepted quote","amount":ms(bs)}]
   +[{"id":x[3],"label":f"{x[2]} (agreed variation)","amount":ms(x[1])}for x in bvs]
   +[{"id":iv.get("invoice_id",""),
   "label":f"Less {_inv_tag(iv)} ({iv.get('kind')or 'paid/sent bill'})",
   "amount":ms(-t)}for iv,t in sg])
   if huk and stb==0:return None,rs,ag,ar,False,hvx
   return(stb if(stb>0 or bvs)else(dfa if dfa>0 else None)),rs,ag,ar,False,hvx
  return None,[],ag,ar,False,hvx
 nl=(j.get("notes")or "").lower()
 if hv or "rolled-up" in nl or "rolled up" in nl:return None,[],None,[],True,[]
 huk=any(_c_uk(r[0],r[2],qd)for r in sl)
 if(not hfin)and(hpg or hdp or dn or dfa>0 or huk):
  if qd and qd>it:return qd-it,[],None,[],False,[]
  if dfa>0:return dfa,[],None,[],False,[]
 return None,[],None,[],False,[]
# Compact Board Page helpers.
_P_GROK=set("Page Section Text Segmented Select Input Rows Status Button".split())
_P_PUNCT=tuple(sorted((">>>= ... === !== **= <<= >>= >>> &&= ||= ??= => == != <= >= && || ?? "
"?. ++ -- += -= "
"*= /= %= &= |= ^= << >> **").split(),key=len,reverse=True))
_P_PSTART={x[:k] for x in _P_PUNCT for k in range(1,len(x)+1)}
_P_WC=re.compile(r"[A-Za-z0-9_$]")
_P_ID=re.compile(r"[A-Za-z_$][A-Za-z0-9_$]*")
_P_NUM=re.compile(r"(?:0[xX][0-9a-fA-F]+|(?:\d+\.?\d*|\.\d+)(?:[eE][+-]?\d+)?)")
_P_TAG=re.compile(r"[A-Za-z_$][\w$.-]*")
_P_ATTR=re.compile(r"[A-Za-z_$][\w$-]*")
_P_JSX_PREV={"","(",",","=",":","?","[","{","&&","||","??","=>","return","!"}
_P_RX_WORDS={"return","typeof","case","do","else","in","of","new","delete","void","throw"}
_P_NL_END=set("{([,;:?=*%&|^!~<>.+-")
_P_NL_START=set(")]},.;:?=&|*%<>")
_P_B91="".join(chr(c) for c in range(33,127) if c not in(34,42,92))
def _p_ws(s,i):
 nl=False
 while i<len(s):
  c=s[i]
  if c in " \t\r":i+=1
  elif c=="\n":nl,i=True,i+1
  elif s.startswith("//",i):
   j=s.find("\n",i);i=len(s) if j<0 else j
  elif s.startswith("/*",i):
   j=s.index("*/",i+2);nl,i=nl or "\n" in s[i:j],j+2
  else:break
 return i,nl
def _p_jsx_text(t):
 # JSX whitespace rule: drop blank lines, trim around line breaks, join the rest with one space.
 lines=re.split(r"\r\n|\n|\r",t)
 last=max([k for k,ln in enumerate(lines) if re.search(r"[^ \t]",ln)],default=-1)
 out=""
 for k,ln in enumerate(lines):
  x=ln.replace("\t"," ")
  if k:x=x.lstrip(" ")
  if k<len(lines)-1:x=x.rstrip(" ")
  if x:out+=x if k==last else x+" "
 return out
class _TsxMin:
 """Emit-time TSX minifier: drops comments and spare whitespace, normalises JSX text, keeps every
 type, keeps a line break wherever automatic semicolon insertion could matter, renames
 PAGE_RENAME."""
 def __init__(self,ren=None):self.ren,self.seen=ren or {},{}
 def _id(self,name,ctx):
  self.seen.setdefault(name,set()).add(ctx);return self.ren.get(name,name)
 def run(self,s):
  self.s=s;return self._code(0,False)[0]
 def _code(self,i,close):
  s,out,prev,depth,dot=self.s,[],"",0,False
  while True:
   i,nl=_p_ws(s,i)
   if i>=len(s):
    if close:raise ValueError("Page minify: unexpected end of code")
    return "".join(out),i
   c=s[i]
   if c=="}" and close and depth==0:return "".join(out),i
   raw=None
   if c in "\"'":
    j=i+1
    while s[j]!=c:
     if s[j]=="\n":raise ValueError("Page minify: line break in a string")
     j+=2 if s[j]=="\\" else 1
    j+=1
   elif c=="`":raise ValueError("Page minify: template literals are not supported")
   elif c.isdigit() or(c=="." and s[i+1:i+2].isdigit()):j=_P_NUM.match(s,i).end()
   elif _P_ID.match(s,i):
    j=_P_ID.match(s,i).end();raw=self._id(s[i:j],"dot" if dot else "code")
   elif c=="<" and prev in _P_JSX_PREV and(s[i+1].isalpha() or s[i+1]==">"):raw,j=self._jsx(i)
   elif c=="/" and(prev in _P_RX_WORDS or not prev
    or not(_P_WC.match(prev[-1]) or prev[-1] in ")]}")):
    j,cls=i+1,False
    while cls or s[j]!="/":
     if s[j]=="\n":raise ValueError("Page minify: line break in a regex")
     if s[j]=="\\":j+=1
     elif s[j]=="[":cls=True
     elif s[j]=="]":cls=False
     j+=1
    j=re.compile(r"[a-z]*").match(s,j+1).end()
   else:
    pu=next((x for x in _P_PUNCT if s.startswith(x,i)),c);j=i+len(pu)
    depth+=(pu=="{")-(pu=="}")
   tok=raw if raw is not None else s[i:j]
   if out:
    a,b=prev[-1],tok[0]
    if nl and not(a in _P_NL_END and prev not in("++","--")) and b not in _P_NL_START:
     out.append("\n")
    elif(_P_WC.match(a) and _P_WC.match(b))or(a not in "\"'`)]}" and b not in "\"'`([{"
     and not _P_WC.match(a) and not _P_WC.match(b)
     and((prev+b) in _P_PSTART or(a+b) in _P_PSTART or a+b in("//","/*","+-","-+"))):
     out.append(" ")
   out.append(tok);dot=tok in(".","?.");prev=tok;i=j
 def _jsx(self,i):
  s=self.s;m=_P_TAG.match(s,i+1)
  tag=".".join(self._id(x,"tag") for x in m.group(0).split(".")) if m else ""
  i=m.end() if m else i+1
  raw_tag=m.group(0) if m else ""
  out=["<"+tag]
  while True:
   i,_=_p_ws(s,i)
   if s.startswith("/>",i):
    out.append("/>");return "".join(out),i+2
   if s[i]==">":
    out.append(">");i+=1;break
   if s[i]=="{":
    t,i=self._code(i+1,True);out.append(" {"+t+"}");i+=1;continue
   m=_P_ATTR.match(s,i)
   if not m:raise ValueError("Page minify: bad JSX attribute")
   out.append(" "+self._id(m.group(0),"attr:"+raw_tag))
   i,_=_p_ws(s,m.end())
   if s[i]!="=":continue
   i,_=_p_ws(s,i+1)
   if s[i] in "\"'":
    j=s.index(s[i],i+1)+1;out.append("="+s[i:j]);i=j
   else:
    t,i=self._code(i+1,True);out.append("={"+t+"}");i+=1
  while True:
   if s.startswith("</",i):
    j=s.index(">",i);nm=s[i+2:j].strip()
    out.append("</"+".".join(self.ren.get(x,x) for x in nm.split("."))+">" if nm else "</>")
    return "".join(out),j+1
   if s[i]=="{":
    t,i=self._code(i+1,True);out.append("{"+t+"}");i+=1
   elif s[i]=="<":
    t,i=self._jsx(i);out.append(t)
   else:
    j=i
    while s[j] not in "<{":j+=1
    out.append(_p_jsx_text(s[i:j]));i=j
_PAGE_CODE={}
def _page_code():
 """Minify the readable template once per process: core head/loader/body, late code parts."""
 if _PAGE_CODE:return _PAGE_CODE
 head,body=_page_tpl()
 core,late,cur,opt=[],[],None,[]
 for ln in body.split("\n"):
  if ln in("//@late","//@late gapb"):cur=[];opt.append(ln!="//@late")
  elif ln=="//@end":late.append("\n".join(cur));cur=None
  elif cur is not None:cur.append(ln)
  else:core.append(ln)
 core="\n".join(core)
 pre=("const BIZ = \"\", NPARTS = 0, CAP_NOTE = \"\", CAP_WHERE = \"\";\n"
 "const KEYS: string[] = [];\n"
 "const CAP_HID: Record<string, number> = {};\nconst CAP_CUT: string[] = [];\n"
 "const CAP_WIN: Record<string, string> = {};\n")
 scan=_TsxMin()
 for x in(head,pre,PAGE_LOADER,core,*late):scan.run(x)
 tfields=set(re.findall(r"([A-Za-z_$][\w$]*)\??:",head))
 tfields-=set(re.findall(r"\btype ([A-Za-z_$][\w$]*)",head))
 bad=sorted(n for n in PAGE_RENAME if n in tfields
  or any(c.startswith("attr:")and(c[5:][:1].islower()
  or c[5:] in _P_GROK) for c in scan.seen.get(n,())))
 if bad:raise ValueError("Page rename list has outside names: "+", ".join(bad))
 pool=[chr(c) for c in range(65,91)]+[chr(c) for c in range(97,123)]
 pool+=[a+b for a in pool for b in pool+[str(d) for d in range(10)]]
 pool=[x for x in pool if x not in scan.seen and x not in("do","if","in","as","is","of")]
 ren={}
 for n in PAGE_RENAME:
  if n not in scan.seen:continue
  up=n[0].isupper() and "tag" in scan.seen[n]
  x=next(x for x in pool if(x[0].isupper() or not up));pool.remove(x);ren[n]=x
 mn=_TsxMin(ren)
 alias="".join(f"type {ren[t]}={t};" for t in("string","boolean","number","CSSProperties",
 "HTMLButtonElement","HTMLDivElement"))
 imp,rest=head.split('} from "grok/canvas";',1)
 head_m=_TsxMin().run(imp+'} from "grok/canvas";')+"\n"+mn.run(rest)
 # Block-scoped `let` in place of `const` (2 bytes each; tsc --strict checks the Page).
 # Value nulls (after ? : ( , = [ { & ! or ||; never a type's |null) read the one `_` null.
 vp=r"(?:(?<=[?:(,=\[{&!])|(?<=\|\|))"
 # Repeated style/string literals and String() read short top-level constants (pure minification).
 sp=(("_b","1px solid "),("_b2","2px solid "),("_b3","1.5px solid "),("_c","center"),
 ("_t","transparent"),("_i","inline-flex"),("_d","10px 12px"),("_e","8px 12px"))
 cp=(("_f6","fontWeight:600"),("_f7","fontWeight:700"),("_F",'display:"flex"'),
 ("_W",'flexWrap:"wrap"'),("_A",'alignItems:"center"'),("_L",'textAlign:"left"'),
 ("_P",'cursor:"pointer"'),("_N",'whiteSpace:"nowrap"'),("_O",'overflow:"hidden"'),
 ("_s1","fontSize:11"),("_s2","fontSize:12"),("_s3","fontSize:13"),("_s4","fontSize:14"),
 ("_s5","fontSize:15"),("_m2","marginTop:2"),("_m4","marginTop:4"),("_m6","marginTop:6"),
 ("_m8","marginTop:8"))
 def lt(x):
  x=re.sub(r"(onClick=\{\()(\w+):MouseEvent<\w+>\)=>",r"\1\2)=>",x)
  x=re.sub(r"(^|[;{])const ",r"\1let ",x,flags=re.M)
  x=re.sub(vp+r"false(?![\w$])","!1",x)
  x=re.sub(vp+r"true(?![\w$])","!0",x)
  x=re.sub(vp+r"null(?![\w$])","_",x)
  x=re.sub(vp+r"undefined(?![\w$])","_u",x)
  x=re.sub(r"\bString\(","_S(",x)
  for k,v in cp:x=re.sub(r"(?<=[{,])"+re.escape(v)+r"(?=[,}])","..."+k,x)
  for k,v in sp:x=re.sub(r'(?<=[?:(,[{+])"'+re.escape(v)+'"',k,x)
  return x
 ct=ren["CSSProperties"]
 pfx=("const _=null,_u=undefined,_S=String,"
 +",".join(f'{k}="{v}"' for k,v in sp)+","
 +",".join(f"{k}:{ct}={{{v}}}" for k,v in cp)+";")
 _PAGE_CODE.update(ren=ren,head=head_m+alias,pre=pre,loader=mn.run(PAGE_LOADER),
 core=pfx+lt(mn.run(core)),
 late=[lt(mn.run(x))+";" for x in late],opt=opt,tpl=(head,body))
 return _PAGE_CODE
def _page_pack(data):
 """DATA -> 91-char text: 4-byte length, 4-byte FNV-1a, raw LZMA1 (lc3 lp0 pb0) of the JSON."""
 import lzma
 raw=json.dumps(data,ensure_ascii=True,separators=(",",":")).encode("ascii")
 h=2166136261
 for b in raw:h=((h^b)*16777619)&0xFFFFFFFF
 lz=lzma.compress(raw,format=lzma.FORMAT_RAW,filters=[{"id":lzma.FILTER_LZMA1,
 "preset":6,"lc":3,"lp":0,"pb":0}])
 bs=struct.pack("<II",len(raw),h)+lz
 out,acc,nb=[],0,0
 for b in bs:
  acc|=b<<nb;nb+=8
  if nb>=13:
   v=acc&8191;acc>>=13;nb-=13;out.append(_P_B91[v%91]+_P_B91[v//91])
 if nb:out.append(_P_B91[(acc&8191)%91]+_P_B91[(acc&8191)//91])
 return "".join(out)
def page_unpack(txt):
 """Python mirror of the Page's unpack (tests and canvas_readable)."""
 import lzma
 s=re.sub(r"\s","",txt);bs=bytearray();acc=nb=0
 for i in range(0,len(s)-1,2):
  acc|=(_P_B91.index(s[i])+91*_P_B91.index(s[i+1]))<<nb;nb+=13
  while nb>7:bs.append(acc&255);acc>>=8;nb-=8
 n,h=struct.unpack("<II",bytes(bs[:8]))
 dec=lzma.LZMADecompressor(format=lzma.FORMAT_RAW,filters=[{"id":lzma.FILTER_LZMA1,
 "lc":3,"lp":0,"pb":0,
 "dict_size":1<<26}])
 raw=dec.decompress(bytes(bs[8:]),max_length=n)
 h2=2166136261
 for b in raw:h2=((h2^b)*16777619)&0xFFFFFFFF
 if len(raw)!=n or h2!=h:raise ValueError("Board Page data check failed")
 return _p_ids(json.loads(raw.decode("ascii")))
def _p_ids(d):
 """As the Page's unpack: each breakdown's id is its key."""
 for k,b in d.get("breakdowns",{}).items():b["id"]=k
 return d
def _page_assemble(part0,parts):
 """What the bot does: WriteCanvas part-00, then one EditCanvas per part (its last marker)."""
 src=part0
 for p in parts:
  mk="/*CODE*/" if p.endswith("/*CODE*/") else "/*PARTS*/"
  assert src.count(mk)==1,"publish marker missing"
  src=src.replace(mk,p,1)
 return src
def _page_src(data,biz,note="",where="",hid=None,cut=(),win=None):
 c=_page_code();packed=_page_pack(data)
 # The gap-B code part (light records, lost jobs, roll-ups) only when the data has any.
 late=[x for x,o in zip(c["late"],c["opt"])if not o or data.get("arc")or data.get("lostJobs")]
 nd=max(1,-(-len(packed)//(PAGE_PART_BYTES-32)))
 step=-(-len(packed)//nd)
 # Code part k: SEEN.push(k);K.<name>=...  Data part k: "<k><count>" (2 digits each), the 8-hex
 # FNV-1a of those 4 digits + text, then the text. The Page checks all of it before unpacking.
 parts=[f"SEEN.push({k});"+x+"/*CODE*/" for k,x in enumerate(late,1)]
 keys=[re.match(r"K\.([A-Za-z_$][\w$]*)=",x).group(1) for x in late]
 tot=len(late)+(len(packed)+step-1)//step
 for k in range(0,len(packed),step):
  no=f"{len(parts)+1:02d}{tot:02d}";parts.append(f'"{no}{_p_fnv(no+packed[k:k+step]):08x}'
  f'{packed[k:k+step]}",/*PARTS*/')
 assert len(parts)==tot<100
 hid_s=",".join(f"{json.dumps(k)}:{v}" for k,v in sorted((hid or {}).items()))
 pre=(f"const BIZ = {json.dumps(biz,ensure_ascii=True)}, NPARTS = {len(parts)}, "
 f"KEYS: string[] = [{','.join(json.dumps(x) for x in keys)}], "
 f"CAP_NOTE = {json.dumps(note,ensure_ascii=True)}, "
 f"CAP_WHERE = {json.dumps(where,ensure_ascii=True)};\n"
 f"const CAP_HID: Record<string, number> = {{{hid_s}}};\n"
 f"const CAP_CUT: string[] = [{','.join(json.dumps(x) for x in cut)}];\n"
 "const CAP_WIN: Record<string, string> = {"+",".join(f"{json.dumps(k)}:{json.dumps(v)}"
 for k,v in sorted((win or {}).items()))+"};\n")
 part0=(c["head"]+"\nconst PARTS: string[] = [/*PARTS*/];\n"
 "const K: Record<string, (p: any) => any> = {};\nconst SEEN: number[] = [];\n"
 "/*CODE*/\n"+_TsxMin(c["ren"]).run(pre)+"\n"+c["loader"]+"\n"+c["core"]+"\n")
 return part0,parts
def _p_fnv(t):
 h=2166136261
 for ch in t:h=((h^ord(ch))*16777619)&0xFFFFFFFF
 return h
PAGE_SPLIT_BYTES=10_000
PAGE_SPLIT_SHELL=('export default function App() { return (<Page title={BOARD_TITLE} width="wide">'
'<Text>{BOARD_TITLE+" still loading - page code"}</Text></Page>); } /*')
def _page_split(part0,limit=PAGE_SPLIT_BYTES):
 """Fallback split of part-00.tsx into <= limit B compilable pieces."""
 core=_page_code()["core"]+"\n";sh=_page_split_old(part0)
 if not part0.endswith(core)or "*/" in core or "//*/" in part0 or sh in part0:
  raise ValueError("Page split: unexpected part-00")
 a,pcs,cur,nb=part0[:-len(core)],[],"",0
 tot=len(core.encode("utf-8"));cap=-(-tot//-(-tot//(limit-40)))+30
 for ch in core:
  w=len(ch.encode("utf-8"))
  if nb+w>cap:
   back=len(cur)-len(cur.rstrip("*"))
   pcs.append(cur[:len(cur)-back]);cur=cur[len(cur)-back:];nb=len(cur.encode("utf-8"))
  cur+=ch;nb+=w
 pcs.append(cur)
 return[a+sh+"//*/\n"]+[x+"//*/" for x in pcs[1:]]+[pcs[0]]
def _page_split_old(part0):
 """`type X=any;` for each type the code before the Page body uses but only the body defines
 (so piece-01 type checks), BOARD_TITLE (the Page's own title), then PAGE_SPLIT_SHELL."""
 c=_page_code()["core"]+"\n";a=part0[:-len(c)];tn=lambda t:re.findall(r"\btype ([\w$]+)=",t)
 b=re.search(r'const [\w$]+=("(?:[^"\\]|\\.)*"),NPARTS=\d',a)
 if not b:raise ValueError("Page split: unexpected part-00")
 return "".join(f"type {n}=any;" for n in dict.fromkeys(tn(c))if n not in tn(a)
 and re.search(rf"(?<![\w$]){re.escape(n)}(?![\w$])",a))+"const BOARD_TITLE="+json.dumps(
 json.loads(b.group(1))+" board")+";"+PAGE_SPLIT_SHELL
def _p_day(j,*ks):
 """First date found in these job fields ("Fri 27 Nov 2026" or ISO)."""
 for k in ks:
  v=str(j.get(k)or "").strip()
  try:return dt.datetime.strptime(v,"%a %d %b %Y").date()
  except ValueError:
   if pd(v):return pd(v)
 return None
def _p_act(j):
 """Needs action: never left out of the Page, never cut."""
 return bool(j.get("needsEye")or j.get("stuck")or j.get("stageStuck")or j.get("blocked")
 or j.get("waits")or j.get("thisWeek")or j.get("overdueDays")or j.get("openChecks")
 or j.get("hasDraftInvoice")or j.get("crDrafts")or j.get("faceFlags")
 or(dec((j.get("money")or{}).get("owing"))or 0)>0)
_p_fin=lambda j:_p_day(j,"finishedOn","stageEnteredOn","updated","created")
_p_pdn=lambda j:bool(j.get("done")and j.get("paid"))
def _p_least(n,fits):
 lo,hi=0,n
 while lo<hi:
  m=(lo+hi)//2
  if fits(m):hi=m
  else:lo=m+1
 return lo
def _p_drop(d,out):
 """Page copy without these jobs; each column breakdown then lists only the jobs on the Page."""
 d=json.loads(json.dumps(d));gone={j["id"]for j in out};pre=tuple(f"job:{x}:" for x in gone)
 d["jobs"]=[j for j in d["jobs"] if j["id"] not in gone]
 d["breakdowns"]={k:v for k,v in d["breakdowns"].items() if not k.startswith(pre)}
 d["breakdownOrder"]=[k for k in d.get("breakdownOrder")or[] if not k.startswith(pre)]
 return d
def _p_col(d,j):
 cs=d["columns"]
 return next((c for c in cs if c.get("name")==j.get("column")),cs[-1]if cs else{})
def _p_colfix(d,c,line):
 b=d["breakdowns"].get(c.get("breakdownId")or "")
 if not b:return
 js=[j for j in d["jobs"] if _p_col(d,j)is c];o={j["id"]:i for i,j in enumerate(js)};n=len(js)
 s=lambda k:sum((dec((j.get("money")or{}).get(k))or D(0))for j in js)
 sx=d.get("taxSuffix")or "";sx=sx if all(j.get("moneyTaxSuffix",sx)==sx for j in js)else ""
 b["rows"]=sorted((r for r in b.get("rows")or[] if r.get("id")in o),key=lambda r:o[r["id"]])
 b["figure"]=b["expected"]=str(n);b["moneyTotal"]=f"{s('owing'):.2f}"
 b["totalLabel"]=(f"Total: {n} job{'s'*(n!=1)} | Inv {fm(s('invoiced'))} / Paid "
 f"{fm(s('paid'))} / Owing {fm(s('owing'))}{sx}")
 b["note"]=(b.get("note","")+" "+line).strip()
def _p_recent(a,j):
 return bool(_p_fin(j)and(not a or(a-_p_fin(j)).days<=PAGE_DONE_DAYS))
# Light records for Paid & Done jobs taken off the board columns.
def _p_end(v):
 a,b=str(v.get("start")or ""),str(v.get("end")or "")
 r=r"(.+ \d{4}) (\d{1,2}:\d\d[ap]m)";m,n=re.fullmatch(r,a),re.fullmatch(r,b)
 return n.group(2)if m and n and m.group(1)==n.group(1)else b
def _p_vis(v):
 """[purpose, start, end] and, when the visit has them, crew ("" = no crew yet) and van; then
 its note (after hours; moved from when, and why) when it has one (gap fix E: G14, G15)."""
 x=[v.get("purpose")or "",v.get("start")or "",_p_end(v)]
 if v.get("xn"):return x+[v.get("crew"),v.get("van")or "",v["xn"]]
 if v.get("van"):return x+[v.get("crew"),v["van"]]
 return x+([v["crew"]]if v.get("crew")is not None else[])
def _p_inc(j,pf,bds):
 """A job's income lines when its invoice totals less credit notes are not its profit income
 (GST registered: income is ex GST): the board's own job income breakdown lines, which add up."""
 iv=j.get("invoices")or[];s=sum(((dec(i.get("total"))or D(0))*(-1 if i.get("isCredit")else 1)
 for i in iv),D(0));b=bds.get((j.get("bIds")or{}).get("profit_income"))or{}
 if dec(pf.get("revenue"))in(None,s)or b.get("kind")!="money":return[]
 return[[[r.get("label",""),r.get("detail",""),r.get("amount","")]for r in b.get("rows")or[]]]
def _p_ifl(i):
 """An invoice's Page flags (the Page sorts an invoice into Owing / Drafts / Paid / Check these /
 Overdue / On hold by them): "" when none; else [d(raft) b(ad total) r(eview) u(nverified),
 chase]."""
 f="".join(c for c,k in zip("dbru",("isDraft","badTotal","needsReview","unverified"))if i.get(k))
 ch=str(i.get("chase")or "");ch="" if ch=="on" else ch
 return[f,ch]if f or ch else[]
def _p_arc(j,bds=None):
 g=lambda o,*ks:[o.get(k)if o.get(k)is not None else "" for k in ks]
 t,pf,m=j.get("time"),j.get("profit"),j.get("money")or{}
 return[j["id"],j.get("client",""),j.get("shortTitle",""),j.get("lane",""),j.get("column",""),
 j.get("start",""),j.get("finishedOn",""),[_p_vis(v)for v in j.get("visits")or[]],
 [g(q,"id","version","status","total","sentOn","validUntil")+[int(bool(q.get("isAccepted")))]
 for q in j.get("quotes")or[]],
 [g(i,"id","label","kind","status")+[""if i.get("statusLabel")==i.get("status")else
 i.get("statusLabel")or ""]+g(i,"total","paid","credited","owing","due","sentOn","taxLabel",
 "creditFor")+[int(bool(i.get("isCredit")))]+_p_ifl(i)for i in j.get("invoices")or[]],
 [g(x,"id","invoiceId","amount","receivedOn","howKnown")for x in j.get("payments")or[]],
 [t.get("totalLabel",""),[g(x,"label","hoursLabel")for x in t.get("people")or[]],
 t.get("sourceLabel")or ""]if t else 0,
 g(j,"labourCost","labourSourceLabel","receiptsCost","estCost","actualCost")
 +[int(bool(j.get("costPartial"))),j.get("costMissing")or[],j.get("quoted")or ""]
 +([j["stillToBill"]]if j.get("stillToBill")else[]),
 g(pf,"profit","label","marginPct","heading","revenue","receipts","labour")+_p_inc(j,pf,bds or{})
 if pf else 0,
 g(m,"invoiced","paid","owing","credited"),g(j,"nextStep","progress")
 ]+([j["finish"]]if j.get("finish")and not j.get("finishedOn")else[])
QCLOSED_RE=re.compile(r"accept|declin|lost|cancel|expir|supersed|reject",re.I)
def _p_mon(s):
 """'Wed 6 Jan 2027' (or ISO) -> '2027-01'."""
 d=_p_day({"x":s},"x")
 return d.strftime("%Y-%m")if d else ""
_p_am=lambda a:_p_mon(a[6]or a[5])or "undated"
def _p_iso(s):
 """The Page's isoD: the first ISO date or 'D Mon YYYY' anywhere in s (a visit's start has a time
 after it), as 'YYYY-MM-DD'; '' when there is none."""
 s=str(s or "");m=re.search(r"\d{4}-\d\d-\d\d",s)
 if m:return m.group(0)
 m=re.search(r"(\d{1,2}) ([A-Z][a-z][a-z]) (\d{4})",s)
 i="JanFebMarAprMayJunJulAugSepOctNovDec".find(m.group(2))if m else-1
 return f"{m.group(3)}-{i//3+1:02d}-{int(m.group(1)):02d}"if m and i>=0 and i%3==0 else ""
_p_n=lambda v:dec(str(v or ""))or D(0)
_p_v=lambda v:None if v in("",None)else str(v)
def _p_qop(q):return not q[6]and not QCLOSED_RE.search(q[2]or "")
def _p_qac(q):return bool(q[6])or bool(re.search("accept",q[2]or "",re.I))
def _p_ig(x):
 """The Page's invoice groups (invR): c credit note, d draft, o owing, p paid, x check these."""
 f=x[14]if len(x)>14 else ""
 if x[13]:return "c"
 if "d" in f:return "d"
 if x[3]!="cancelled"and "b" not in f and _p_n(x[8])>0:return "o"
 return "p" if not re.search("[bru]",f)and x[3]!="cancelled" else "x"
def _p_iv(a,g,od=None):
 """Items of invoice group g: (sent or due day, kind, the Page row's figure). od: overdue (True) or
 past due on hold (False) as Finance > Overdue sorts them (as of day and money checked in c)."""
 o=[]
 for x in a[9]:
  if _p_ig(x)!=g:continue
  if od is not None:
   d,c=_p_iso(x[9]),_p_iv.c
   if not(c[0]and d and d<c[0]and c[1])or((x[15]if len(x)>15 else "")=="")!=od:continue
  o.append((_p_iso(x[10])or _p_iso(x[9]),x[2],
  None if g=="x" else _p_v(x[8])if g=="o" else("-"+x[5]if x[5]else None)if g=="c" else _p_v(x[5])))
 return o
_p_iv.c=("",False)
def _p_cal(a):
 """The Calendar items of a job (calR): start, planned end, finished, each visit, an invoice due
 with money owing, an open quote's valid-until day."""
 o=[(a[5],"Start")]+([]if a[6]else[(a[16]if len(a)>16 else "","Planned end")])+[(a[6],"Finished")]
 o+=[(v[1],v[0]or "Visit")for v in a[7]]
 o+=[(x[9],"Invoice due (owing)")for x in a[9]if not x[13]and "d" not in(x[14]if len(x)>14 else "")
 and _p_n(x[8])>0]
 o+=[(q[5],"Quote valid until")for q in a[8]if _p_qop(q)]
 return[(_p_iso(d),w,None)for d,w in o if _p_iso(d)]
_p_q=lambda f:lambda a:[(_p_iso(q[4])or _p_iso(q[5]),q[2],_p_v(q[3]))for q in a[8]if f(q)]
_p_j=lambda v:lambda a:[("","",_p_v(v(a)))]if v(a)not in("",None)else[]
PAGE_GROUPS=(
 ("q:open","open quote","open quotes","$","sent in",_p_q(_p_qop)),
 ("q:acc","accepted quote","accepted quotes","$","sent in",
 _p_q(lambda q:not _p_qop(q)and _p_qac(q))),
 ("q:oth","closed quote","closed quotes","$","sent in",
 _p_q(lambda q:not _p_qop(q)and not _p_qac(q))),
 ("i:owe","invoice owing","invoices owing","$","sent in",lambda a:_p_iv(a,"o")),
 ("i:draft","draft","drafts","$","dated",lambda a:_p_iv(a,"d")),
 ("na:d","draft","drafts","$","dated",lambda a:_p_iv(a,"d")),
 ("i:chk","invoice to check","invoices to check","$","sent in",lambda a:_p_iv(a,"x")),
 ("i:paid","paid invoice","paid invoices","$","sent in",lambda a:_p_iv(a,"p")),
 ("i:cred","credit note","credit notes","$","sent in",lambda a:_p_iv(a,"c")),
 ("o:od","overdue invoice","overdue invoices","$","sent in",lambda a:_p_iv(a,"o",True)),
 ("o:hold","invoice on hold","invoices on hold","$","sent in",lambda a:_p_iv(a,"o",False)),
 ("i:stb","job with work to bill","jobs with work to bill","$","",
 _p_j(lambda a:a[12][8]if len(a[12])>8 else "")),
 ("p:pay","payment","payments","$","received in",
 lambda a:[(_p_iso(x[3]),"",_p_v(x[2]))for x in a[10]]),
 ("t:hrs","job with hours","jobs with hours","h","",
 lambda a:[("","",re.sub(r"[^0-9.]","",a[11][0])or "0")]if a[11]else[]),
 ("t:lab","job with labour","jobs with labour","$","",_p_j(lambda a:a[12][0])),
 ("c:rec","job with receipts","jobs with receipts","$","",_p_j(lambda a:a[12][2])),
 ("c:est","job with an estimate","jobs with an estimate","$","",_p_j(lambda a:a[12][3])),
 ("c:act","job with an actual cost","jobs with an actual cost","$","",_p_j(lambda a:a[12][4])),
 ("c:prof","job with a profit","jobs with a profit","$","",
 _p_j(lambda a:a[13][0]if a[13]else "")),
 ("r:off","job","jobs","$","finished in",lambda a:[(_p_iso(a[6])or _p_iso(a[5]),a[0],_p_v(a[14][1])
 or "0.00")]),
 ("cal","item","items","","",_p_cal))
# Groups the Page draws from jobs ON the board columns, this week or lost jobs only (never from a
# paid-and-done job off the columns), or that are made from another group's rows: no roll-up lines.
PAGE_NO_ROLL={"na:":"Home > Needs action: jobs that need action never leave the columns",
 "all:":"Home > All jobs: the board columns (lost jobs: all:lost, kept at every level)",
 "day":"This week by day","crew":"This week by crew","visits":"This week visits",
 "waits":"This week waits","n:":"Other > Notes: notes are not kept for jobs off the columns",
 "i:lost":"lost jobs (DATA.lostJobs, kept at every level)","r:lost":"lost jobs",
 "p:mon":"made from the Payments received rows (p:pay, rolled lines included)",
 "c:dep":"Other > Costs deposits held: jobs not started are never paid and done",
 "m:":"Finance > Money bills to pay and the next 30 days: not job records",
 "r:pb":"Other > Records price book changes: not job records",
 "i:wo":"Finance > Invoices written off: built from every job's records (off the columns too) "
 "in the board data, kept whole at every level"}
def _p_roll(recs,m,ctx=("",False)):
 """Guard level 2: roll one finishing month's light records into group totals."""
 _p_iv.c=ctx;g={}
 for gid,_,_,un,_,f in PAGE_GROUPS:
  by={}
  for a in recs:
   for d,lb,v in f(a):
    b=by.setdefault(d if gid=="cal" else d[:7],[{},"",set()])
    c=b[0].setdefault(lb or "",[0,D(0),False]);c[0]+=1
    if v is not None:c[1]+=_p_n(v);c[2]=True
    b[1]=max(b[1],d);b[2].add(a[0])
  if by:g[gid]=[[k,v[1],len(v[2]),[[lb,c[0],(f"{c[1]:.2f}"if un=="$" else f"{c[1].normalize():f}")
  if c[2]else ""]for lb,c in sorted(v[0].items())]]for k,v in sorted(by.items())]
 return{"m":m,"n":len(recs),"g":g}
def _p_slim(d):
 """The Page never shows the text / HTML board's footnote numbers, a breakdown's check figure or
 the picture board's crop note: its copy leaves out each job's refs, each breakdown's ref and
 expected, the breakdown order and photoCropNote (all stay in the board JSON). Each breakdown's id
 is its key: left out here, the Page's unpack puts it back."""
 d=dict(d);d.pop("breakdownOrder",None);d.pop("photoCropNote",None)
 d["jobs"]=[{k:v for k,v in j.items()if k!="refs"}for j in d["jobs"]]
 d["breakdowns"]={k:{x:y for x,y in b.items()if x not in("ref","expected")and(x!="id"or y!=k)}
 for k,b in d["breakdowns"].items()}
 return d
def _page_window(data):
 """Paid & Done jobs the window leaves off the Page: it keeps those finished in the last
 PAGE_DONE_DAYS days, PAGE_DONE_MAX at most, most recent first (one that needs action always
 stays and counts)."""
 a=pd(str(data.get("asOf")or ""));pdn=[j for j in data["jobs"] if _p_pdn(j)]
 act=[j for j in pdn if _p_act(j)]
 rec=sorted((j for j in pdn if not _p_act(j)and _p_recent(a,j)),key=lambda j:(_p_fin(j),j["id"]),
 reverse=True)
 keep={j["id"]for j in act+rec[:max(0,PAGE_DONE_MAX-len(act))]}
 return[j for j in pdn if j["id"] not in keep]
def _p_hide(data,out,gd,where):
 """Page copy without the windowed jobs (out) and the paid-and-done jobs the guard leaves out
 (gd). Paid & Done on the Page newest finished first. ONE line per column: count and paid total
 of every hidden job there, and what the column still shows. Returns (data, lines, counts)."""
 if not out and not gd:return data,{},{}
 d=_p_drop(data,out+gd);a=pd(str(data.get("asOf")or ""));gi={j["id"]for j in gd}
 d["arc"]=[_p_arc(j,data["breakdowns"])
 for j in sorted(out+gd,key=lambda j:(_p_fin(j)or dt.date.min,j["id"]))]
 pos=[i for i,j in enumerate(d["jobs"])if _p_pdn(j)]
 new=sorted((d["jobs"][i]for i in pos),key=lambda j:(_p_fin(j)or dt.date.min,j["id"]),reverse=True)
 for i,j in zip(pos,new):d["jobs"][i]=j
 win,hid={},{}
 for c in d["columns"]:
  ho=[j for j in out+gd if _p_col(d,j)is c]
  if not ho:continue
  sh=[j for j in d["jobs"]if _p_pdn(j)and _p_col(d,j)is c]
  ka=sum(map(_p_act,sh));k=len(sh)-ka;g=sum(j["id"]in gi for j in ho);n=len(ho)
  mr="most recent "if any(_p_recent(a,j)for j in ho)else ""
  w=[(f"the {k} {mr}" if k>1 else f"the {mr}one ")+f"finished in the last {PAGE_DONE_DAYS} days"
  ]if k else[]
  w+=[f"{ka} that need{'s'*(ka==1)} action"]if ka else[]
  sx=d.get("taxSuffix")or "";sx=sx if all(j.get("moneyTaxSuffix",sx)==sx for j in ho)else ""
  paid=sum((dec((j.get("money")or{}).get("paid"))or D(0))for j in ho)
  hd=f"paid and done job{'s'*(n!=1)}";m=f"({fm(paid)} paid{sx})"
  win[c["key"]]=((f"+ {n} {hd} not in this column {m}: "if g else
  f"+ {n} {'more '*bool(w)}{hd} {m} not in this column: ")
  +("it shows "+" and ".join(w)if w else "none are shown here")
  +(", to keep the Page small (see the note at the top)"if g else "")
  +". Their money, dates and hours are still in Finance, Other and the Calendar. "+where)
  if g:hid[c["key"]]=g
  _p_colfix(d,c,win[c["key"]])
 return d,win,hid
def _page_build(data,force=0):
 """Compact Page plus publish parts. Paid & Done window first (board columns only: every job it
 takes off keeps a light record for Finance, Other and the Calendar). Size guard: over
 PAGE_CAP_BYTES the Page, in order and only as far as needed, takes paid-and-done jobs off the
 columns (oldest finished first; light record kept), then rolls the light records of the oldest
 finishing months into month totals, then cuts breakdown lines, then the long details of other
 jobs (oldest stage entered first), and says so. A job that needs action is never left out or
 cut. The full text board and board JSON always keep everything. force (tests only): levels 1 to
 force run in full whatever the size, for a board too small to need them."""
 tag=str(data.get("asOf") or "")
 where=(f"Everything is still in the full text board (board-{tag}.txt) and the board data file "
 f"(board-{tag}.json): ask me for any job or breakdown.")
 biz=str(data.get("business") or "")
 wout=_page_window(data);d0,win,_=_p_hide(data,wout,[],where)
 def mk(s):
  d,hid,cut,notes,w=s
  note=("This board is too big for one Page, so "+"; ".join(notes)+". "+where)if notes else ""
  d=_p_slim(d);p0,ps=_page_src(d,biz,note,where if notes or w else "",hid,cut,w)
  d=_p_ids(json.loads(json.dumps(d)))  # the data as the Page sees it once unpacked
  return {"single":_page_assemble(p0,ps),"part0":p0,"parts":ps,"data":d,"cut":cut,"hidden":hid}
 big=lambda g:len(g["single"].encode("utf-8"))>PAGE_CAP_BYTES
 drop1=lambda s:sorted((j for j in s[0]["jobs"] if _p_pdn(j)and not _p_act(j)),
 key=lambda j:(_p_fin(j)or dt.date.min,j["id"]))
 def lv1(s,k):
  d,w,hid=_p_hide(data,wout,drop1(s)[:k],where)
  return d,hid,s[2],s[3]+[f"{k} paid and done job{'s are'if k!=1 else ' is'} off the columns"
  " (money, dates and hours still in Finance, Other and the Calendar)"],w
 mons=lambda s:sorted({_p_am(a)for a in s[0].get("arc")or[]if isinstance(a,list)},
 key=lambda m:(m!="undated",m))
 def lv2(s,k):
  d=dict(s[0]);ms_=mons(s)[:k];arc=d["arc"];rl=[a for a in arc if not isinstance(a,list)]
  cx=(_p_iso(str(data.get("asOf")or "")),bool((data.get("moneyStatus")or{}).get("verified")))
  d["arc"]=rl+[_p_roll([a for a in arc if isinstance(a,list)and _p_am(a)==m],m,cx)for m in ms_]
  d["rg"]={x[0]:list(x[1:5])for x in PAGE_GROUPS}
  d["arc"]+=[a for a in arc if isinstance(a,list)and _p_am(a)not in ms_]
  lb=per_lbl(ms_[0])+("" if k==1 else " to "+per_lbl(ms_[-1]))
  return d,s[1],s[2],s[3]+[f"paid and done jobs finished in {lb} are rolled up into month "
  "totals (every total still adds up)"],s[4]
 def lv3(s,k):
  d=json.loads(json.dumps(s[0]))
  cn=("Lines not shown on this Page to keep it small. "
  f"They are in the full text board (board-{tag}.txt).")
  for b in d["breakdowns"].values():
   if b.get("rows") or b.get("extra"):
    b["rows"],b["extra"]=[],[];b["note"]=(b.get("note","")+" "+cn).strip()
  return d,s[1],s[2],s[3]+["breakdown lines are cut (every figure is still shown)"],s[4]
 det=("quotes","invoices","payments","time","heldTime","notes","crewNote")
 drop3=lambda s:sorted((j for j in s[0]["jobs"] if not _p_act(j)and any(j.get(x)for x in det)),
 key=lambda j:(_p_day(j,"stageEnteredOn","created")or dt.date.min,j["id"]))
 def lv4(s,k):
  d=json.loads(json.dumps(s[0]));ids={j["id"]for j in drop3(s)[:k]};cut=list(s[2])
  for j in d["jobs"]:
   if j["id"] not in ids:continue
   for x in det:
    if j.get(x)and x in det[3:5]:del j[x]
    elif j.get(x):j[x]=[]if x in det[:3]else ""
   cut.append(j["id"])
  return d,s[1],cut,s[3]+[f"some details are cut for {k} job{'s'*(k!=1)} (oldest first)"],s[4]
 s=(d0,{},[],[],win);pg=mk(s);level=0
 for f,n in((lv1,lambda s:len(drop1(s))),(lv2,lambda s:len(mons(s))),(lv3,lambda s:1),
 (lv4,lambda s:len(drop3(s)))):
  if not big(pg)and level>=force:break
  level+=1;m=n(s)
  if not m:continue
  if level<=force:s=f(s,m);pg=mk(s);continue
  memo={}
  def fits(k):
   memo[k]=mk(f(s,k));return not big(memo[k])
  k=_p_least(m,lambda k:k>0 and fits(k))
  s=f(s,k);pg=memo.get(k)or mk(s)
 pg.update(level=level,window=s[4],hidden=s[1])
 return pg
def canvas_tsx(data):
 """The compact Board Page source (one file, every publish part already in place)."""
 return _page_build(data)["single"]
def write_page_publish(pdir,pg):
 """board-<as-of>.publish/: part-00.tsx (WriteCanvas) then part-01.txt.. (one EditCanvas each)."""
 pdir.mkdir(parents=True,exist_ok=True)
 for old in pdir.glob("part-*"):
  if re.fullmatch(r"part-\d\d\.(tsx|txt)",old.name):old.unlink()
 (pdir/"part-00.tsx").write_text(pg["part0"],encoding="utf-8")
 for k,p in enumerate(pg["parts"],1):(pdir/f"part-{k:02d}.txt").write_text(p,encoding="utf-8")
 sdir=pdir/"part-00-split"
 sdir.mkdir(exist_ok=True)
 for old in sdir.iterdir():
  if re.fullmatch(r"piece-\d\d\.(tsx|txt)|last-old-text\.txt",old.name):old.unlink()
 for k,p in enumerate(_page_split(pg["part0"]),1):
  (sdir/f"piece-{k:02d}.{'tsx' if k==1 else 'txt'}").write_text(p,encoding="utf-8")
 (sdir/"last-old-text.txt").write_text(_page_split_old(pg["part0"]),encoding="utf-8")
def page_parts_text(src):
 """The packed DATA text inside a compact Page source."""
 m=re.search(r"const PARTS: string\[\] = \[(.*?)/\*PARTS\*/\];",src,re.S)
 if not m:raise ValueError("Not a compact Board Page")
 return "".join(x[12:] for x in re.findall(r'"([^"]*)"',m.group(1)))
def canvas_readable(src):
 """Readable form of a compact Page for review and tests: the template with DATA decoded inline."""
 head,body=_page_tpl()
 body="\n".join(ln for ln in body.split("\n") if ln not in("//@late","//@late gapb","//@end"))
 data=page_unpack(page_parts_text(src))
 return f"{head}const DATA: Data = {json.dumps(data,ensure_ascii=True)};{body}"
# Sheet tab:template header. Export file = tab name in lower case, spaces as hyphens, .csv. The
# first SHEET_REQ tabs are required; export the others whenever the Sheet has them.
SHEET_REQ=11
SHEET_TABS=tuple(tuple(x.strip().split(":"))for x in """Settings:key value notes;
Jobs:job_id title client_id client_name site_address card_type job_type home_app home_app_ref
lane column stage_key progress paid_mark progress_note start_date finish_date date_tag next_step
next_step_due blocked waiting_on quoted_inc_gst invoiced_inc_gst paid_inc_gst owing_inc_gst
estimated_cost_inc_gst costs_inc_gst labour_cost_inc_gst labour_cost_source actual_cost_inc_gst
created updated status notes not_needed open_checks finished_on claim_schedule drive_folder_url
board_archived site_kind deposit_exception home_app_url home_app_url_source home_app_job_id
stage_entered_on crew_note;
Columns:column_id name order lane stage_key counts_as_step checks stuck_after_days stuck_rule
active;
Waiting:wait_id job_id wait expected_by created cleared cleared_how status who last_asked;
Clients:client_id name contact email phone address confirmed notes;
Quotes:quote_id version job_id client_id status drafted approved sent_on sent_how valid_until
total_ex_gst total_inc_gst estimated_cost_inc_gst estimated_cost_source score band reasons
based_on assumptions checks file outcome cold_on tax_treatment gst_amount chase_choice;
Quote lines:quote_id version line item qty unit rate_ex_gst amount_ex_gst based_on assumed
variation_id agreed_on work_starts status;
Invoices:invoice_id invoice_number job_id kind status drafted sent_on sent_how due_date
total_inc_gst paid_inc_gst owing_inc_gst pay_link money_app_ref reminder_status
last_reminder_step last_reminder_on last_checked score band reasons checks file tax_treatment
gst_amount credit_for claim_stage_id row_id issue_key chase chase_amount chase_until chase_note
claim_inc_gst retention_inc_gst retention_released_inc_gst;
Payments:payment_id invoice_id job_id amount_inc_gst received_on how_known recorded_at notes
source_ref;
Drafts:draft_id kind ref job_id status score band reasons created last_saved file bring_back_on
last_offered step due sent_on approved_by approved_at approved_summary next_reprompt_date
auto_reminder approval_binding shown_binding send_ref client_name amount_inc_gst channel
recipient subject body_text invoice_amounts content_hash shown_hash shown_at shown_state
edited_fields approved_hash quote_version send_attempt_id document_fingerprint send_state
provider_message_ref;
Captures:capture_id received kind source original job_id status score band read_back activity
fingerprint;
Connections:app role how status reads writes never last_checked notes;
Payment allocations:allocation_id payment_id invoice_id job_id amount notes invoice_row_id;
People:person_id name role default_rate status notes business_name abn gst_registered phone email
address;
Timesheets:time_id job_id person_id work_date start_time end_time hours rate amount source
capture_id note status capture_line_id;
Receipts:receipt_id job_id supplier date total_inc_gst tax lines file filed status score band
reasons draft_bill kind payee_id bill_number due_date paid_inc_gst owing_inc_gst pay_status
reminder_id oncharge_percent oncharge_ref retention_inc_gst;
Receipt allocations:allocation_id receipt_id job_id kind amount note;
Money snapshot:line_id period source kind amount ref note as_of status basis report_ref;
Visits:visit_id job_id purpose start end event_id status crew van series_id occurrence_on
price_inc_gst invoice_id note;
Activity:activity_id at kind what undo_until undone;
Reminders:reminder_id what kind due_on amount remind_days repeats status done_on bill_line_id
created notes;
Price book:price_book_id item unit rate_ex_gst kind based_on how_known last_checked locked status;
Lessons:lesson_id applies_to scope rule value came_from status agreed_on last_used times_used;
Bill payments:bill_payment_id receipt_id payee_id job_id paid_on amount_inc_gst gst_amount
tax_withheld how_paid recorded_at source_ref notes;
Retention:retention_id job_id side party_id party_name contract_inc_gst percent cap_percent
pc_release_percent dlp_months pc_on dlp_ends_on held_inc_gst released_inc_gst balance_inc_gst
status reminder_id created notes
""".split(";"))
def _sheet_fn(tab):return tab.lower().replace(" ","-")+".csv"
def check_sheet_dir(sdir):
 """Is this folder a complete Sheet export? A line per file with its row count; PROBLEM for a
 missing required file, a header that is not the template's or a row wider than its header.
 Trailing empty cells left off are fine. Returns (lines, number of problems)."""
 sdir,out,bad,ids=Path(sdir),[],[],{}
 for n,(tab,hd) in enumerate(SHEET_TABS):
  fn,want=_sheet_fn(tab),hd.split();p=sdir/fn
  if not p.exists():
   if n<SHEET_REQ:bad.append(f"{fn} is missing: export the {tab} tab")
   else:out.append(f"{fn}: not exported (fine only if the Sheet has no {tab} tab)")
   continue
  try:
   with open(p,newline="",encoding="utf-8-sig")as f:rows=[r for r in csv.reader(f)if any(r)]
  except(OSError,ValueError,csv.Error)as x:
   bad.append(f"{fn} cannot be read as CSV text ({x})");continue
  hdr=[c.strip()for c in rows[0]]if rows else[]
  # A renamed column: a name the template does not have, sitting where a template column is
  # missing, with template columns after it (column 1 always counts: a lost header row).
  k=next((i for i,(a,b) in enumerate(zip(hdr,want))if a not in want and b not in hdr
  and(i==0 or any(c in want for c in hdr[i+1:]))),-1)
  need=[c for c in(TABS.get(fn[:-4])or("",""))[1].split()if c not in hdr]
  miss,more=sum(c not in hdr for c in want),sum(c not in want for c in hdr)
  if not hdr:bad.append(f"{fn} is empty: the header row is missing")
  elif k>=0:bad.append(f'{fn} header: column {k+1} is "{hdr[k]}", the template has "{want[k]}"')
  elif need:bad.append(f"{fn} header: missing {', '.join(need)}")
  note=", ".join(x for x in(f"older Sheet: {miss} newer columns not there" if miss else "",
  f"{more} columns the template does not have" if more else "",
  "columns in another order than the template" if not miss+more and hdr!=want else "")if x)
  note=f" ({note})" if hdr and note else ""
  wide=[i+1 for i,r in enumerate(rows)if any(c.strip()for c in r[len(hdr):])]
  if hdr and wide:
   bad.append(f"{fn} row {wide[0]} has more cells than the header: "
   "save the text exactly as read")
  out.append(f"{fn}: {max(0,len(rows)-1)} rows{note}")
  j=hdr.index("job_id")if "job_id" in hdr else -1
  ids[fn]={r[j].strip()for r in rows[1:]if len(r)>j>=0}
 jobs=ids.get("jobs.csv")
 for fn,refs in ids.items():
  lost=sorted(refs-jobs-{""})if jobs else[]
  if lost:out.append(f"NOTE: {fn} names {len(lost)} job(s) not in jobs.csv (first {lost[0]}): "
  "if jobs.csv was cut short, export the Jobs tab again")
 out+=[f"PROBLEM: {b}" for b in bad]
 out.append(f"SHEET CHECK: {len(bad)} problem{'s'*(len(bad)!=1)}: fix and export again" if bad
 else f"SHEET CHECK: OK ({len(ids)} files)")
 return out,len(bad)
def _pub_load(pdir):
 """A publish set from disk: part-00 and the parts in order."""
 pdir=Path(pdir);fs=sorted(pdir.glob("part-[0-9][0-9].txt"))
 if not(pdir/"part-00.tsx").is_file()or[f.name for f in fs]!=[
  f"part-{k:02d}.txt" for k in range(1,len(fs)+1)]:
  raise ValueError(f"{pdir} is not a complete publish set: render the board again")
 return _rd(pdir/"part-00.tsx"),[_rd(f)for f in fs]
def _rd(f):return f.read_bytes().decode("utf-8")
def _pub_mark(p):return "/*CODE*/" if p.endswith("/*CODE*/") else "/*PARTS*/"
def _edit1(src,old,new):
 """One EditCanvas: the old text must be there exactly once."""
 if not old or src.count(old)!=1:raise ValueError("old text is not there exactly once")
 return src.replace(old,new,1)
PAGE_SPLIT_END="//*/\n"
def _pub_states(pdir):
 """Every source the Page holds on the way, each with what to do next: the publish steps, the
 data-only refresh edits (the .refresh folder beside the set) and the page-code pieces. After
 the pieces the source keeps one extra last line, `//*/`: still the same Page."""
 pdir=Path(pdir);p0,ps=_pub_load(pdir);m,src,out=len(ps),p0,[]
 for k in range(m+1):
  out.append((src,"IDENTICAL" if k==m else f"{k} of {m} parts in, next: part-{k+1:02d}.txt "
  f"(old text = {_pub_mark(ps[k])})"))
  if k<m:src=_edit1(src,_pub_mark(ps[k]),ps[k])
 full,rdir,back=src,pdir.with_suffix(".refresh"),[]
 n=len(list(rdir.glob("edit-*-old.txt")))
 try:
  for k in range(n,0,-1):
   src=_edit1(src,_rd(rdir/f"edit-{k:02d}-new.txt"),_rd(rdir/f"edit-{k:02d}-old.txt"))
   back.append((src,f"refresh: {k-1} of {n} edits in, next: edit-{k:02d} "
   f"(old text = edit-{k:02d}-old.txt, new text = edit-{k:02d}-new.txt)"))
 except(OSError,ValueError):back=[]
 out=back[::-1]+out
 out+=[(s+PAGE_SPLIT_END,t)for s,t in out]
 sd=pdir/"part-00-split";sp=sorted(sd.glob("piece-[0-9][0-9].t*"))
 if len(sp)>1 and(sd/"last-old-text.txt").is_file():
  src=_rd(sp[0])
  for k in range(1,len(sp)):
   last=k==len(sp)-1
   out.append((src,f"page code: {k} of {len(sp)} pieces in, next: part-00-split/{sp[k].name} "
   f"(old text = {'all of last-old-text.txt' if last else '//*/'})"))
   src=_edit1(src,_rd(sd/"last-old-text.txt")if last else "//*/",_rd(sp[k]))
 return full,out
def _page_body(raw,p0):
 """The Page source inside a ReadCanvas result: wrapper lines before the first line of the Page
 code and closing-tag lines after its last line are dropped."""
 i=raw.find(p0.encode("utf-8")[:40])
 return re.sub(rb"(?:\s*</[A-Za-z_][\w:.-]*>)+\s*$",b"",raw[max(i,0):]).rstrip(b"\n")+b"\n"
def _same_to(a,b):
 """How many leading bytes a and b share."""
 lo,hi=0,min(len(a),len(b))
 while lo<hi:
  m=(lo+hi+1)//2
  if a[:m]==b[:m]:lo=m
  else:hi=m-1
 return lo
def page_assemble_info(pdir):
 """The full Page source of a publish set and its size and SHA-256 line."""
 b=_pub_states(pdir)[0].encode("utf-8")
 return b,(f"ASSEMBLED: {len(b)} B sha256 {hashlib.sha256(b).hexdigest()} (part-00.tsx + "
 f"{len(_pub_load(pdir)[1])} parts)")
def verify_page(page_file,pdir):
 """Compare a ReadCanvas result with the publish set. Returns (exit code, lines): 0 IDENTICAL;
 3 what is in and the next step; 1 DAMAGED with the first differing byte."""
 p0,_=_pub_load(pdir);body=_page_body(Path(page_file).read_bytes(),p0);best,bs,bn=None,-1,0
 for s,t in _pub_states(pdir)[1]:
  b=s.encode("utf-8")
  if body==b:
   if t!="IDENTICAL":return 3,[t]
   return 0,[f"IDENTICAL: {len(b)} B sha256 {hashlib.sha256(b).hexdigest()}"]
  n=_same_to(body,b);sc=n+min(_same_to(body[::-1],b[::-1]),min(len(body),len(b))-n)
  if sc>bs:best,bs,bn=(b,t),sc,n
 b,t=best
 return 1,[f"DAMAGED: first differing byte {bn} (Page {len(body)} B; nearest: "
 f"{t.split(',')[0]}, {len(b)} B)",f"Page has: {body[bn:bn+60]!r}",f"expected: {b[bn:bn+60]!r}",
 "Publish again from step 1 on the same Page (WriteCanvas part-00.tsx, stored board_page_id)."]
def _part_ok(s):
 if len(s)<16 or not s.startswith('"')or not s.endswith('",'):return False
 b=s[1:-2]
 return bool(re.match(r"\d{4}[0-9a-f]{8}",b)and int(b[4:12],16)==_p_fnv(b[:4]+b[12:]))
def _min_diff_edit(src,old_s,new_s):
 dst=_edit1(src,old_s,new_s);a=_same_to(old_s,new_s)
 b=_same_to(old_s[a:][::-1],new_s[a:][::-1])
 oi,oj,ni,nj,side=a,len(old_s)-b,a,len(new_s)-b,0
 while True:
  o,n=old_s[oi:oj],new_s[ni:nj]
  if o and n and src.count(o)==1 and dst.count(n)==1 and src.replace(o,n,1)==dst:return o,n
  mv=False
  if(side%2==0 or oj>=len(old_s))and oi>0:oi-=1;ni-=1;mv=True
  elif oj<len(old_s):oj+=1;nj+=1;mv=True
  elif oi>0:oi-=1;ni-=1;mv=True
  if not mv:return old_s,new_s
  side+=1
def write_page_refresh(pdir,page_file):
 """Safe data-only refresh edits: whole-part swaps, unique numbered markers on count change,
 minimal settings diff; never old=X+/*PARTS*/ -> /*PARTS*/. Replayed both ways before write."""
 pdir=Path(pdir);rdir=pdir.with_suffix(".refresh")
 if rdir.is_dir():
  for old in rdir.iterdir():
   if re.fullmatch(r"edit-\d\d-(old|new)\.txt|refresh\.txt",old.name):old.unlink()
 if page_file is None:return ""
 no="REFRESH: full publish needed ({}): publish steps 1 and 2 on the same Page"
 p0,ps=_pub_load(pdir);full=_pub_states(pdir)[0]
 try:cur=_page_body(Path(page_file).read_bytes(),p0).decode("utf-8")
 except(OSError,ValueError):return no.format("the Page file cannot be read")
 tail=PAGE_SPLIT_END if cur.endswith("\n"+PAGE_SPLIT_END)else ""
 if tail:cur=cur[:-len(tail)]
 if cur==full:return "REFRESH: nothing to send, the Page already matches this board"
 mk,nc,q="/*PARTS*/",sum(p.endswith("/*CODE*/")for p in ps),p0
 for p in ps[:nc]:q=_edit1(q,"/*CODE*/",p)
 c=_page_code();x3="\n"+c["loader"]+"\n"+c["core"]+"\n"
 i=q.index(mk);x1,rest=q[:i],q[i:];a=rest.index("/*CODE*/\n")+9
 x2,pre=rest[:a],rest[a:len(rest)-len(x3)]
 if not(rest.endswith(x3)and cur.startswith(x1)and cur.endswith(x3)and cur.count(x2)==1):
  return no.format("the Page code changed, or the Page is not this board")
 j=cur.index(x2);old_d,old_pre=cur[len(x1):j],cur[j+len(x2):len(cur)-len(x3)]
 if not re.fullmatch(r'(?:"[^"\\\n]*",)*',old_d):
  return no.format("the data on the Page is not in whole parts")
 olds=re.findall(r'"[^"]*",',old_d);news=[p[:-len(mk)]for p in ps[nc:]]
 if not olds:return no.format("the Page has no data parts yet")
 if not all(_part_ok(o)for o in olds):return no.format("the data on the Page is damaged")
 eds,st,mc=[],cur+tail,0
 def add(o,n,w):
  nonlocal st
  st=_edit1(st,o,n);eds.append((o,n,w))
 def mkn():
  nonlocal mc;mc+=1;return f"/*RF_SLOT_{mc:05d}*/"
 try:
  if len(olds)==len(news)and olds[0][3:5]==news[0][3:5]:
   diff=[k for k in range(len(olds))if olds[k]!=news[k]]
   if len(diff)==1:
    k=diff[0];add(olds[k][:-1],news[k][:-1],f"swap data part {k+1} of {len(news)}")
    if old_pre!=pre:add(*_min_diff_edit(st,old_pre,pre),"update the settings line")
   elif len(diff)>=2:
    m1=mkn();add(olds[-1],m1,f"hold slot for data part {len(olds)} of {len(olds)}")
    for k in diff:
     if k<len(olds)-1:add(olds[k][:-1],news[k][:-1],f"swap data part {k+1} of {len(news)}")
    if old_pre!=pre:add(*_min_diff_edit(st,old_pre,pre),"update the settings line")
    add(m1,news[-1],f"put in part-{nc+len(news):02d}.txt")
   elif old_pre!=pre:add(*_min_diff_edit(st,old_pre,pre),"update the settings line")
  else:
   m=mkn();add(olds[-1],m,f"take out old data part {len(olds)} of {len(olds)}")
   for k in range(len(olds)-2,-1,-1):
    m2=mkn();add(olds[k]+m,m2,f"take out old data part {k+1} of {len(olds)}");m=m2
   if old_pre!=pre:add(*_min_diff_edit(st,old_pre,pre),"update the settings line")
   for k in range(len(news)-1):
    m2=mkn();add(m,news[k]+m2,f"put in part-{nc+k+1:02d}.txt");m=m2
   add(m,news[-1],f"put in part-{nc+len(news):02d}.txt")
 except ValueError:st=""
 nb=lambda s:len(s.encode("utf-8"))
 if st!=full+tail or any(max(nb(o),nb(n))>PAGE_PART_BYTES for o,n,_ in eds):
  return no.format("the edits would not give the same Page")
 bk=full+tail
 try:
  for o,n,_ in reversed(eds):bk=_edit1(bk,n,o)
 except ValueError:bk=""
 if bk!=cur+tail:return no.format("the edits are not uniquely reversible")
 rdir.mkdir(parents=True,exist_ok=True)
 info=[f"Data-only refresh: {len(eds)} EditCanvas edits, in order, on the stored Page.",
 f"Page code sha256 {hashlib.sha256((x1+x2+x3[1:]).encode('utf-8')).hexdigest()} "
 "(the Page now and this board: the same).",
 f"Result: {nb(st)} B, the same source as a full publish."]
 for k,(o,n,what) in enumerate(eds,1):
  for x,s in(("old",o),("new",n)):(rdir/f"edit-{k:02d}-{x}.txt").write_bytes(s.encode("utf-8"))
  info.append(f"edit-{k:02d}: {what} (old {nb(o)} B, new {nb(n)} B)")
 (rdir/"refresh.txt").write_text("\n".join(info)+"\n",encoding="utf-8")
 return (f"REFRESH: data only, {len(eds)} edits ({sum(nb(o)+nb(n)for o,n,_ in eds)} B) "
 f"in {rdir}")
def main(argv=None):
 ap=argparse.ArgumentParser()
 ap.add_argument("--self-check",action="store_true")
 ap.add_argument("--write-sheet-snapshot",action="store_true")
 ap.add_argument("--requester-role",default="owner")
 for f in("--sheet-dir","--as-of","--out","--period","--check-sheet-dir","--assemble",
 "--verify-page","--publish","--page-now"):ap.add_argument(f)
 a=ap.parse_args(argv)
 if a.self_check:print(f"{RENDERER_VERSION} {sha256_self()}");return 0
 if(a.requester_role or "").strip().lower()!="owner":
  ap.error("Board access is owner-only; non-owner board modes have been removed.")
 if a.check_sheet_dir:
  out,bad=check_sheet_dir(a.check_sheet_dir);print("\n".join(out));return 1 if bad else 0
 if a.assemble or a.verify_page:
  try:
   if a.verify_page:rc,out=verify_page(a.verify_page,a.publish or "")
   else:
    b,ln=page_assemble_info(a.assemble);rc,out=0,[ln]
    if a.out:Path(a.out).write_bytes(b)
  except(OSError,ValueError)as x:rc,out=1,[f"ERROR: {x}"]
  print("\n".join(out));return rc
 d_chk,_tm=parse_as_of(a.as_of)
 if not(a.sheet_dir and a.as_of and a.out)or not d_chk:ap.error("bad args")
 hp,tp,pp=render_board(Path(a.sheet_dir),a.as_of,Path(a.out),
 period_in=a.period or "",requester_role=a.requester_role,
 write_sheet_snapshot=a.write_sheet_snapshot)
 tag=d_chk.isoformat()
 outp=Path(a.out)
 print(f"HTML: {hp}\nTXT: {tp}\nPNG: {pp or 'skipped'}")
 print(f"JSON: {outp/('board-'+tag+'.json')}")
 print(f"PAGE: {outp/('board-'+tag+'.canvas.tsx')}")
 print(f"PUBLISH: {outp/('board-'+tag+'.publish')}")
 ln=write_page_refresh(outp/('board-'+tag+'.publish'),a.page_now)
 if ln:print(ln)
 return 0
if __name__=="__main__":sys.exit(main())
```
