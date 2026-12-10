**Skill split instructions.** Load only for a first-use write or rewrite of the board, with all five renderer skills (`trade-business-manager-renderer-1` to `-renderer-5`, in order), by the steps at the top of part 1. This is part 3 of 5: write every line of its fenced `python` block, each line followed by exactly one newline character, to `part-3.py`. It must be 93,075 bytes, SHA-256 `aaf7bb8a0f709fb23b95e902029359979c2d442775b18054190a2c469653d573`.

```python
"BreakdownBox MoneySnapBox FullJobPanel Card Breakdown HeldTime Job JMonth ReopenedArch "
"ColInfo PLine PnlPer Headline BRow TInfo JProf JMJob View QL Data Src TP TD READY "
"LOAD_MSG BIZ CAP_NOTE CAP_HID CAP_CUT CAP_WHERE unpack unlzma unpackB91 fnvS partErr PERR "
"PBAD KEYS CAP_WIN "
"TR UI MONS WDAYS WIN_DAYS WIN_MAX p2 isoD dObj addD dLbl byDt tWhere winRows grpB lnB rf "
"HTMLButtonElement HTMLDivElement "
"tBrd tMut tAcc tFf tPri tRadL tSub tElev tAccS tStr tRadM fig cut keep tot onKey onFocus "
"row oOpen chip "
"TRow Grp TabRow "
"CalView ad rk txt cell old all ob bx nm month off setOff day setDay "
"items wide mon m0 m1 first ym "
"nWk nav sel inM SUBS at goTab goSub goRec tab setTab subs setSubs tb setTb calW setCalW "
"calM setCalM "
"calD setCalD setWide fit AD jBy tm grpBy tR mR naG wk wkDay crewK visR waitR qOpen qR qAcc "
"invR invG odR holdR payR calR win GW "
"winNotes srcChips hlCards topBox needsYou tog go rad "
"arcJobs yrRows payMon ARC AJ LJ Roll mL mEnd lj bm NOFF nOf ARCM arcBds XB RL hd wd "
"remLine RMS FXI CO_S isDk isCo CoTag coOnly setCoOnly coSet coBg coBrd coBtn allJobs "
"allLost lco cs").split()
def render_board(sdir,as_of_in,out_dir,period_in="",*,requester_role="owner",
write_sheet_snapshot=False,**legacy):
 _require_owner_board(requester_role=requester_role,**legacy)
 sel_raw=(period_in or "").strip()
 if sel_raw and not re.match(r"^\d{4}-\d{2}$",sel_raw):
  if sel_raw.lower()in("staff","crew","limited","guest","bookkeeper","owner"):
   raise PermissionError(
   "Board access is owner-only; non-owner board modes have been removed.")
  raise ValueError(f"Bad period value: {period_in!r}")
 as_of,as_of_tm=parse_as_of(as_of_in)
 if not as_of:raise ValueError(f"Bad as-of value: {as_of_in!r}")
 global _REF_YR
 _prev_yr,_REF_YR=_REF_YR,as_of.year
 ref_at=f"{fd(as_of)}, {as_of_tm}"
 sel_per=sel_raw or as_of.strftime("%Y-%m")
 chk,lanes,pinv_idx,pbi_idx,ijob=[],{},{},{},{}
 unpaid,wjob,byc,byc_j,held_shared,held_alloc=[],{},{},{},{},{}
 pay_missing=not(sdir/"payments.csv").exists()
 inv_missing=not(sdir/"invoices.csv").exists()
 t={k:read_tab(sdir,k,chk)for k in
 "settings jobs columns waiting clients quotes quote-lines invoices payments "
 "drafts captures connections payment-allocations bill-payments retention".split()}
 _cr_tax(t["invoices"])
 hts=(sdir/"timesheets.csv").exists()
 hrec=(sdir/"receipts.csv").exists()
 hms=(sdir/"money-snapshot.csv").exists()or(sdir/"money_snapshot.csv").exists()
 rec_rows=read_tab(sdir,"receipts",chk)if hrec else[]
 alloc_rows=read_tab(sdir,"receipt-allocations",chk)if(
 (sdir/"receipt-allocations.csv").exists()
 or(sdir/"receipt_allocations.csv").exists())else[]
 ms_rows=read_tab(sdir,"money-snapshot",chk)if hms else[]
 pmap={}
 if(sdir/"people.csv").exists():
  for pr in read_tab(sdir,"people",chk):
   pid=pr.get("person_id","")
   if pid:pmap[pid]=pr
 ts_all=[]
 ts_by_job={}
 if hts:
  for tr in read_tab(sdir,"timesheets",chk):
   ts_all.append(tr)
   tjid=tr.get("job_id","")
   if tjid:ts_by_job.setdefault(tjid,[]).append(tr)
 pay_bad_cols=any(c.startswith("Missing columns in payments.csv")for c in chk)
 inv_bad_cols=any(c.startswith("Missing columns in invoices.csv")for c in chk)
 sm={r.get("key",""):r.get("value","")for r in t["settings"]}
 biz=sm.get("business_name")or "Business Manager"
 gst_on=sm.get("gst_registered","yes")=="yes"
 tnm=sm.get("tax_name")or "GST"
 tax_r=dec(sm.get("tax_rate"))or D(10)
 tsfx,ex_sfx=(f" inc {tnm}",f" ex {tnm}")if gst_on else("","")
 rev_all=_issued_rev_list(t["invoices"],tax_r,gst_on)
 rec_by_job,rec_all,unconf_j,split_err_j,split_det_j=_resolve_rec_allocs(
 rec_rows,alloc_rows,gst_on,chk)
 mapp_on=(sm.get("money_app")or "none").strip().lower()not in("","none")
 want_snap=hms or mapp_on or bool(period_in)or hrec or hts
 sources=[]
 for cr in t["connections"]:
  app=cr.get("app","")
  if not app:continue
  st_l=(cr.get("status")or "").lower()
  nt_l=(cr.get("notes")or "").lower()
  cd,ctm=parse_dt_val(cr.get("last_checked",""))
  failed=any(w in st_l for w in("fail","error","broken","disconnect","offline"))
  if not failed and("failed" in nt_l and "read" in nt_l):failed=True
  if failed:
   prev=f" (last read {fd(cd)}{' '+ctm if ctm else ''})" if cd else " (not read today)"
   sources.append({"app":app,"text":f"{app} failed{prev}","ok":False})
  elif any(w in st_l for w in("not set up","not_set_up","skipped")):
   sources.append({"app":app,"text":f"{app} not set up","ok":True})
  elif cd==as_of:
   sources.append({"app":app,
   "text":f"{app} read today"+(f" {ctm}" if ctm else ""),"ok":True})
  elif cd:
   sources.append({"app":app,
   "text":f"{app} not read today (last read {fd(cd)}{' '+ctm if ctm else ''})",
   "ok":False})
  else:
   sources.append({"app":app,"text":f"{app} not read today","ok":False})
 act=[j for j in t["jobs"]if not is_archived(j)]
 lost_jobs=_lost_jobs(sdir,t,chk)
 all_jm={j.get("job_id",""):j for j in t["jobs"]if j.get("job_id")}
 uns_c=[c for c in t["captures"]if c.get("status")=="unsorted"]
 held_time,htj,htb=build_held_time(ts_all,pmap,all_jm,act)
 _add_uns_time(uns_c,all_jm,act,held_time,htj,htb)
 inv_jm={i.get("invoice_id",""):i.get("job_id","")for i in t["invoices"]
 if i.get("invoice_id")}
 jmeta=lambda jid:(all_jm.get(jid,{}).get("client_name","")or "Unknown client",
 short_title(all_jm.get(jid,{}).get("title","")or jid))
 hvs,vjob,v_items,vclashes,vclash_by_job,vwarns,vnocrew,(dbl,dbl_ln)=_build_visits_data(
 sdir,act,jmeta,chk,as_of,sm,pmap)
 nxt_v,past_v=_next_booked(v_items,_parse_dt_obj(f"{as_of} {as_of_tm}"))
 nc_back=_nc_links(act)
 cols=[]
 for k,c in enumerate(t["columns"],1):
  nm=c.get("name")or c.get("stage_key")or c.get("column_id")or f"Col {k}"
  if "name" in c and not c["name"]:chk.append(f"Columns {nm}: missing name")
  ov=c.get("order","")
  try:oi=int(ov)if ov else k
  except ValueError:chk.append(f"Columns {nm}: bad order '{ov}'");oi=k
  cols.append((oi,k,{**c,"name":nm}))
 for _,_,c in sorted(cols):
  if(c.get("active")or "yes").lower()=="yes":
   lanes.setdefault(c.get("lane")or "main",[]).append(c)
 mcols=lanes.get("main")or(next(iter(lanes.values()))if lanes else[])
 jl=lambda j:lanes.get(j.get("lane")or "main",mcols)
 is_co_jid=lambda jid:bool(jid and is_callout_job(all_jm.get(jid,{})))
 col_defs,dcol_sk,dcol_nm,lane_dcol=[],{},{},{}
 for lnm in(["main"]if "main" in lanes else[])+[k for k in lanes if k!="main"]:
  for c in lanes[lnm]:
   cn=c.get("name","")
   sk=lc(c,"stage_key")
   cnl=cn.strip().lower()
   dc=(dcol_sk.get(sk)if sk else None)or(dcol_nm.get(cnl)if cnl else None)or(
   dcol_nm.get(sk)if sk else None)
   if not dc:
    dc=cn
    col_defs.append((dc,lnm,dc,c.get("stage_key","")))
    if sk:dcol_sk[sk]=dc
    if cnl:dcol_nm[cnl]=dc
   lane_dcol[(lnm,cn)]=dc
 cmap_id={c["client_id"]:c for c in t["clients"]if c.get("client_id")}
 cmap_nm={c["name"].lower():c for c in t["clients"]if c.get("name")}
 dmap={d["ref"]:d for d in t["drafts"]if d.get("ref")and d.get("status")in(
 "Waiting for your yes","queued (after hours)","held (away)")}
 inv_by_id,inv_by_rid,irid,used_rids={},{},{},set()
 for iidx,inv in enumerate(t["invoices"]):
  iid=inv.get("invoice_id","")
  rid=_inv_rid(inv,iidx,used_rids)
  irid[iidx]=rid
  inv_by_rid[rid]=(iidx,inv)
  inv_by_rid[rid.upper()]=(iidx,inv)
  if iid:inv_by_id.setdefault(iid,[]).append((iidx,inv))
 shared_iids={iid for iid,rows in inv_by_id.items()
 if sum(1 for _,iv in rows if not is_credit(iv)and inv_state(iv)!="cancelled")>1}
 for iid in sorted(shared_iids):
  lrs=[iv for _,iv in inv_by_id[iid]if not is_credit(iv)and inv_state(iv)!="cancelled"]
  if all(_inv_sep_lbl(iv)for iv in lrs):continue
  jids=", ".join(iv.get("job_id","?")for iv in lrs)
  chk.append(f"Shared invoice ID {iid} ({jids}): payments held off balances until matched")
 abp,seen_aids={},set()
 def _add_al(al):
  aid=(al.get("allocation_id")or "").strip()
  if aid and aid.lower()in seen_aids:return
  if aid:seen_aids.add(aid.lower())
  apid=(al.get("payment_id")or "").strip()
  if apid:abp.setdefault(apid,[]).append(al)
 for al in t["payment-allocations"]:_add_al(al)
 for p in t["payments"]:
  apid=(p.get("payment_id")or "").strip()
  if apid and apid not in abp:
   for al in _parse_note_allocs(p,apid):_add_al(al)
 vpays,pay_malf,ppid,has_ref=_parse_pays(t,as_of,abp,chk)
 last_good=_read_lg_sheet(ms_rows)
 if last_good is None:
  for lgp in(out_dir/"board-last-good-money.json",sdir/"last-good-money.json"):
   if lgp.exists():
    try:last_good=json.loads(lgp.read_text(encoding="utf-8"));break
    except(OSError,ValueError):pass
 (lhr,lim,miv,inv_unv,pay_unv,unv_what,unv_t,unv_d,unv_a,
 cur_pay_tot,cur_pay_cnt,unv_rsn,money_unv,lg_sum)=_verify_exports(
 t,act,vpays,ppid,irid,
 (inv_missing,inv_bad_cols,pay_missing,pay_bad_cols,pay_malf,has_ref),
 last_good,chk,as_of_tm)
 (pinv_idx,pbi_idx,alloc_app,cr_inv_idx,cr_by_inv_idx,bad_cr,
 pend_ref_idx)=_apply_pays_credits(
 t,vpays,ppid,abp,inv_by_rid,inv_by_id,shared_iids,chk,held_shared,held_alloc,jmeta)
 snap_invs,unv_sent=[],[]
 for iidx,i in enumerate(t["invoices"]):
  iid,rid=i.get("invoice_id",""),irid[iidx]
  rwt=(i.get("total_inc_gst")or "").strip()
  tts=dec_strict(rwt)
  p,cr,icd=pinv_idx.get(iidx,D(0)),cr_inv_idx.get(iidx,D(0)),is_credit(i)
  ist=inv_state(i,p)
  bdt,rrs,bdp=False,"",""
  if icd and iidx in bad_cr:
   ist,rrs="review","invalid credit target or amount"
  elif ist=="live" and tts is None:
   ist,bdt="review",True
   bdp="total missing" if not rwt else f"invalid total '{rwt}'"
   rrs="blank total (not $0)" if not rwt else f"non-numeric total '{rwt}' (not $0)"
   chk.append(f"Invoice {iid}: {rrs} - confirm the total so it can be counted")
  elif ist=="live" and not icd and tts==D(0):
   txt_z=" ".join(i.get(k)or "" for k in("reasons","checks","notes"))
   if not ZERO_OK_RE.search(txt_z):
    ist,bdt,bdp="review",True,fm(D(0))
    rrs="$0.00 total needs your confirmation before closing"
    chk.append(f"Invoice {iid}: {rrs}")
  elif ist=="review":
   st_s=i.get("status")or "(blank)"
   rrs="not clearly sent or paid"
   amt_s=fm(tts)if tts is not None else "total missing"
   chk.append(f"Review invoice {iid} ({amt_s}): status '{st_s}' is not clearly sent or "
   "paid - confirm whether it's sent or paid")
  tot=tts if tts is not None else D(0)
  raw_o=D(0)if(money_unv or ist!="live" or icd)else max(D(0),tot-p-cr)
  hrf_v=D(0)if(money_unv or ist!="live" or icd)else min(raw_o,pend_ref_idx.get(iidx,D(0)))
  o=max(D(0),raw_o-hrf_v)
  if hrf_v>0:
   chk.append(f"Refund of {fm(hrf_v)} on paid {iid}: confirm whether to add a matching credit "
   "note (reminders held)")
  rec=(i,tot,p,o,pd(i.get("due_date")),iidx,ist,rid,cr,bdt,rrs,False,bdp,hrf_v)
  ijob.setdefault(i.get("job_id",""),[]).append(rec)
  if not money_unv and ist=="live" and not icd and o>0:unpaid.append(rec)
  if not money_unv and bdt and not icd and lc(i,"status")!="paid":unv_sent.append(rec)
  snap_invs.append({
  "row_id":rid,"invoice_id":iid,"invoice_number":i.get("invoice_number")or iid,
  "job_id":i.get("job_id",""),"kind":i.get("kind")or "invoice",
  "status":i.get("status",""),"state":ist,"sent_on":i.get("sent_on",""),
  "due_date":i.get("due_date",""),"total_inc_gst":ms(tot),"credits":ms(cr),
  "allocations":alloc_app.get(iidx,[]),"paid":ms(p),"owing":ms(o),
  "credit_for":_credit_for(i),
  })
 for lg_i in miv:
  fake={
  "invoice_id":lg_i.get("invoice_id")or lg_i["row_id"],
  "invoice_number":lg_i.get("invoice_number")or lg_i.get("invoice_id",""),
  "job_id":lg_i.get("job_id",""),"kind":lg_i.get("kind")or "invoice",
  "status":lg_i.get("status")or "sent","sent_on":lg_i.get("sent_on",""),
  "due_date":lg_i.get("due_date",""),"total_inc_gst":lg_i.get("total_inc_gst","0.00"),
  "row_id":lg_i["row_id"],"credit_for":lg_i.get("credit_for",""),
  }
  rec_r=(fake,dec(fake["total_inc_gst"])or D(0),dec(lg_i.get("paid"))or D(0),
  dec(lg_i.get("owing"))or D(0),pd(fake["due_date"]),-1,"live",lg_i["row_id"],
  dec(lg_i.get("credits"))or D(0),False,"",True,"",D(0))
  ijob.setdefault(fake["job_id"],[]).append(rec_r)
 wd_all=[d for d in t["drafts"]
 if d.get("status")=="Waiting for your yes" and not _ddone(d,inv_by_id)]
 qbi={}
 for qr in t["quotes"]:
  q_id=qr.get("quote_id","")
  if q_id:qbi.setdefault(q_id,[]).append(qr)
 ready_d,blocked_d=[],[]
 for d in wd_all:
  blk_act=draft_blocker(d,inv_by_id,sm,qbi)
  if blk_act:blocked_d.append((d,blk_act))
  else:ready_d.append(d)
 cold=[q for q in t["quotes"]if q.get("status")=="sent"
 and pd(q.get("cold_on"))and pd(q.get("cold_on"))<=as_of]
 cold_j={q.get("job_id","")for q in cold}
 ws_idx=WDAYS.get((sm.get("week_starts")or "monday").strip().lower(),0)
 wk_start=as_of-dt.timedelta(days=(as_of.weekday()-ws_idx)%7)
 wk_end=wk_start+dt.timedelta(days=6)
 wk_range=f"{fd(wk_start)} to {fd(wk_end)}"
 wk,older_od,seen_ood=[],[],set()
 def add_ood(kind,rid,d,jid,desc):
  key=(kind,rid)
  if key in seen_ood:return
  seen_ood.add(key)
  dl=(as_of-d).days
  cl,_st=jmeta(jid)
  ns=(all_jm.get(jid,{}).get("next_step")or "Review").strip()
  older_od.append((dl,jid,cl,desc,ns,d))
 aw=lambda d,s,od=1,jid="",k="":wk.append((d,s,bool(od and is_late_date(d,as_of)),jid,k or s))if(
 d and wk_start<=d<=wk_end)else 0
 def jname(jid,jm=None):
  jm=all_jm.get(jid)if jm is None else jm
  if not jm:return jid or "Unknown client"
  jc=jm.get("client_name","")or "Unknown client"
  jt=short_title(jm.get("title",""))
  return f"{jc} - {jt}" if jt else jc
 for w in[w for w in t["waiting"]if w.get("status")=="open"]:
  wjob.setdefault(w.get("job_id",""),[]).append(w)
  mw=[k for k in("who","expected_by")if not w.get(k)]
  if mw:chk.append(f"Waiting {w.get('wait_id')or '?'}: missing {', '.join(mw)}")
  wd_d=pd(w.get("expected_by"))
  wjid=w.get("job_id","")
  wcl,_wst=jmeta(wjid)
  if wd_d and wk_start<=wd_d<=wk_end:
   aw(wd_d,f"Wait ({jname(wjid)}): {w.get('wait','')}",1,wjid,
   f"Wait ({wjid} {wcl}): {w.get('wait','')}")
  elif wd_d and wd_d<wk_start:
   add_ood("wait",w.get("wait_id")or f"{wjid}:{w.get('wait','')}",wd_d,wjid,
   f"Wait: {w.get('wait','')}")
 nns_j=[]
 blk_j=[j for j in act if j.get("blocked")=="yes"]
 week_jobs=set()
 work_vdates=set()
 for vd,vjid,vpk,vobj,so,eo in v_items:
  if not vd or vobj.get("status")=="done":continue
  if vpk=="work":work_vdates.add((vjid,vd))
  if wk_start<=vd<=wk_end:
   vcl,_vst=jmeta(vjid)
   tm_s=(f"{fmt_hm(so.hour,so.minute)}-{fmt_hm(eo.hour,eo.minute)}"
   if(so and eo)else(vobj.get("start","").split(" ",4)[-1]))
   cs=((f" - {vobj['crew'] or 'no crew yet'}" if "crew" in vobj else "")
   +(" (clash)" if vobj.get("clash")else "")
   +(f" ({vobj['offDay']})" if vobj.get("offDay")else ""))
   aw(vd,f"{vobj['purpose']} {tm_s} {jname(vjid)}{cs}".replace("  "," "),0,vjid,
   f"{vobj['purpose']} {tm_s} {vjid} ({vcl}){cs}".replace("  "," "))
   week_jobs.add(vjid)
 for j in act:
  jid=j.get("job_id","")
  cl=j.get("client_name","")or "Unknown client"
  sd,fn_d=pd(j.get("start_date")),pd(j.get("finish_date"))
  nd=pd(j.get("next_step_due"))if j.get("next_step")else None
  jn=jname(jid,j)
  if(jid,sd)not in work_vdates:aw(sd,f"Start {jn}",0,jid,f"Start {jid} ({cl})")
  aw(fn_d,f"Planned end {jn}",0,jid,f"Planned end {jid} ({cl})")
  if nd:
   if wk_start<=nd<=wk_end:aw(nd,f"{jn}: {j['next_step']}",1,jid,
   f"{jid} ({cl}): {j['next_step']}")
   if is_late_date(nd,as_of):add_ood("next",jid,nd,jid,f"Next: {j['next_step']}")
  for d in(sd,fn_d,nd):
   if d and wk_start<=d<=wk_end:week_jobs.add(jid)
  for w in wjob.get(jid,[]):
   d=pd(w.get("expected_by"))
   if d and wk_start<=d<=wk_end:week_jobs.add(jid)
 for inv,_t,_p,_o,due,*_rest in unpaid:
  iid,ijid=_inv_tag(inv),inv.get("job_id","")
  icl,_ist=jmeta(ijid)
  ch_m,ch_l,_ca,ch_u,_cn=_inv_chase_info(inv)
  if ch_m!="on":
   if ch_u and wk_start<=ch_u<=wk_end:
    aw(ch_u,f"{ch_l} review {iid} ({jname(ijid)})",0,ijid,
    f"{ch_l} review {iid} ({ijid} {icl})")
    week_jobs.add(ijid)
   continue
  if due and wk_start<=due<=wk_end:
   aw(due,f"Inv {iid} ({jname(ijid)})",1,ijid,f"Inv {iid} ({ijid} {icl})")
   week_jobs.add(ijid)
  elif due and due<wk_start:
   add_ood("inv",iid,due,ijid,f"Invoice {iid} unpaid")
 wk.sort(key=lambda x:(not x[2],x[0],x[4]))
 wk[:]=[x[:4]for x in wk]
 older_od.sort(key=lambda x:(-x[0],x[1],x[3]))
 ood_by_job={}
 for item in older_od:ood_by_job.setdefault(item[1],[]).append(item)
 wpays=[]if money_unv else sorted(
 [x for x in vpays if x[0]not in ppid and x[2]and wk_start<=x[2]<=wk_end],
 key=lambda x:(x[2],x[1].get("payment_id",""),x[0]))
 mwk=D(0)if money_unv else sum((x[3]for x in wpays),D(0))
 d7_s=as_of-dt.timedelta(days=6)
 p7=[]if money_unv else sorted(
 [x for x in vpays if x[0]not in ppid and x[2]and d7_s<=x[2]<=as_of],
 key=lambda x:(x[2],x[1].get("payment_id",""),x[0]))
 m7=D(0)if money_unv else sum((x[3]for x in p7),D(0))
 ql_ver=_build_ql_ver(t["quote-lines"])
 lkey=lambda x:(int(x["line"])if x["line"].isdigit()else 999,x["item"])
 q_max_ver={}
 for q in t["quotes"]:
  qid=q.get("quote_id","")
  vnum=int(q["version"])if(q.get("version")or "").isdigit()else 0
  if qid:q_max_ver[qid]=max(q_max_ver.get(qid,0),vnum)
 qmap={}
 for q in t["quotes"]:
  qid,ver=q.get("quote_id",""),q.get("version","")
  vnum=int(ver)if ver.isdigit()else 0
  qls=ql_ver.get((qid,ver),[])
  if not qls and not ver:qls=ql_ver.get((qid,""),[])
  qst=q.get("status","")
  is_cur=(vnum==q_max_ver.get(qid,0))and qst.lower()!="superseded"
  is_acc=qst.lower()=="accepted"
  raw_qt=(q.get("total_inc_gst","")or q.get("total","")).strip()
  qtd_v=dec(raw_qt)if raw_qt else None
  q_tl=_doc_tax_lbl(q,gst_on,is_quote=True)
  qmap.setdefault(q.get("job_id",""),[]).append({
  "id":qid,"version":ver,"status":qst,
  "total":ms(qtd_v)if qtd_v is not None else raw_qt,
  **({"taxLabel":q_tl}if q_tl else{}),
  "sentOn":fd(pd(q.get("sent_on"))),"validUntil":fd(pd(q.get("valid_until"))),
  "score":q.get("score",""),"band":q.get("band",""),
  "assumptions":q.get("assumptions",""),
  "chaseChoice":_quote_chase_lbl(q,all_jm.get(q.get("job_id",""))),
  "isCurrent":is_cur,"isAccepted":is_acc,"linesMissing":len(qls)==0,
  "lines":sorted(qls,key=lkey),
  })
 jobs,jextra=[],{}
 upa=sum((r[3]for r in unpaid),D(0))
 mln=len(lanes)>1
 for j in act:
  jid,orig_col=j.get("job_id",""),j.get("column","")
  jlane=j.get("lane")or "main"
  lcols=jl(j)
  ti,cl=j.get("title",""),j.get("client_name","")
  stitle=short_title(ti)
  cl_r=cmap_id.get(j.get("client_id",""))or cmap_nm.get(cl.lower(),{})
  c_ph,c_em,c_ct=cl_r.get("phone",""),cl_r.get("email",""),cl_r.get("contact","")
  addr=j.get("site_address","")
  raw_notes=j.get("notes")or ""
  if PRIV_RE.search(raw_notes):
   chk.append(f"Private or sensitive wording in {jid} notes - review before sharing")
  all_invs=ijob.get(jid,[])
  sl=[r for r in all_invs if r[6]=="live" and not is_credit(r[0])]
  qlist=qmap.get(jid,[])
  q_dec=dec(j.get("quoted_inc_gst"))
  trate=dec(sm.get("tax_rate")or "10")or D(10)
  bad_invs=[r for r in all_invs if r[9]and not is_credit(r[0])]
  has_bad_inv=bool(bad_invs)
  has_bad_fin=any(is_final(r[0],r[2],q_dec)or(r[0].get("kind")or "").strip().lower()in(
   "","invoice")for r in bad_invs)
  has_bad_paid=any((r[0].get("status")or "").strip().lower()=="paid" for r in bad_invs)
  pend_refs=[(r[0].get("invoice_id")or "invoice",r[13])for r in sl if r[13]>0]
  has_pend_ref=(not money_unv)and bool(pend_refs)
  ct=sum((r[8]for r in sl),D(0))
  it,pt,ot=(sum((r[k]for r in sl),D(0))for k in(1,2,3))
  pt+=sum((r[2]for r in bad_invs),D(0))
  has_fin_inv=any(is_final(r[0],r[2],q_dec)for r in sl)
  is_credited=(not money_unv)and has_fin_inv and ot==0 and ct>0 and pt<=0
  ipd=(not money_unv)and has_fin_inv and ot==0 and(not is_credited)and(not has_pend_ref)
  has_prog=any(is_progress(r[0])for r in sl)
  has_prog_paid=(not money_unv)and has_prog and(not has_fin_inv)and ot==0 and pt>0
  has_prog_unp=(not money_unv)and has_prog and(not has_fin_inv)and ot>0
  has_dep_live=any((r[0].get("kind")or "").lower()=="deposit" for r in sl)
  has_dep_paid=((not money_unv)and has_dep_live and(not has_fin_inv)
  and(not has_prog_paid)and ot==0 and pt>0)
  has_uk=any(_c_uk(r[0],r[2],q_dec)for r in sl)
  has_uk_paid=(not money_unv)and has_uk and(not has_fin_inv)and ot==0 and pt>0
  dfi=[r for r in all_invs if r[6]=="draft"
  and(r[0].get("kind")or "").lower()!="deposit" and not is_credit(r[0])]
  dfa=sum((r[1]for r in dfi),D(0))
  orig_sk=stage_for(orig_col,lcols,j)
  juv=money_unv and(bool(sl or any(r[11]for r in all_invs))
  or(bool(inv_unv)and(is_fin(j,as_of)or orig_sk in("invoiced","paid","done")
  or(dec(j.get("paid_inc_gst"))or D(0))>0 or bool(j.get("paid_mark")))))
  lji=[lim[r[7]]for r in sl if r[7]in lim]if(juv and lhr)else[]
  lod=sum((dec(x.get("owing"))or D(0)for x in lji),D(0))if lji else None
  los=ms(lod)if lod is not None else ""
  lds=(last_good.get("checkedAt")or "")if(last_good and lji)else ""
  lg_was_paid=(bool(lji)and lod==0 and any(x.get("state")=="live"
  and(x.get("kind")or "").lower()not in("deposit","progress","progress claim",
  "progress_claim","claim","credit","credit note","credit_note")for x in lji)
  and(sum((dec(x.get("paid"))or D(0)for x in lji),D(0))>0
  or sum((dec(x.get("credits"))or D(0)for x in lji),D(0))==0))
  sheet_was_paid=(orig_sk in("paid","done")
  or lc(j,"paid_mark")in("paid","yes","paid in full"))
  cur_paid_intact=((not pay_unv)and has_fin_inv and pt>0
  and all(max(D(0),r[1]-r[2]-r[8])==0 for r in sl))
  ukp=money_unv and(lg_was_paid or sheet_was_paid or cur_paid_intact)
  nci,wol=no_charge_info(j),_wo_of(all_invs)
  nc_ok=bool(nci)and not has_fin_inv and ot==0 and not money_unv
  wo_ok=bool(wol)and has_fin_inv and ot==0 and not money_unv
  ipd_s=ipd and not wo_ok
  col=money_col(j,lcols,sl,ipd,orig_col,as_of,money_unv,
  credited=is_credited,unv_paid=ukp,bad_fin=has_bad_fin,pend_ref=has_pend_ref,q_dec=q_dec,
  closed=nc_ok or wo_ok)
  n,m,pct,done,dsteps,rsteps,ssteps=progress_info(j,lcols,col,as_of)
  if(not inv_unv)and(not has_bad_fin)and(not has_bad_inv):
   stb,strc,agt,agr,bms,hvx=_c_fin_stb(
   j,qlist,sl,it,dfa,has_fin_inv,has_prog,has_dep_paid,done,gst_on,trate,as_of)
  else:
   stb,strc,agt,agr,bms,hvx=None,[],None,[],False,[]
  if nc_ok:stb=None
  ps=f"{n} of {m}"
  if done:
   if money_unv:
    pl=f"{ps}, finished, {'paid at last check' if ukp else 'balance unverified'}"
   elif is_credited:pl=f"{ps}, finished, credited"
   elif has_pend_ref:pl=f"{ps}, finished, refund pending credit"
   elif has_bad_fin:pl=f"{ps}, finished, amount unverified"
   elif ipd:pl=f"{ps}, finished, paid"
   elif has_uk_paid:pl=f"{ps}, finished, invoice paid"
   elif has_prog_paid:
    pl=f"{ps}, finished, {'invoice paid' if(stb is None or stb<=0)else 'progress paid'}"
   else:pl=f"{ps}, finished, not paid"
  else:
   pl=ps
  if done and(nc_ok or wo_ok):pl=f"{ps}, finished, {'no charge' if nc_ok else 'written off'}"
  if nc_back.get(jid):pl+=f"; no-charge follow-up {_and(nc_back[jid])}"
  od=0 if money_unv else max(((as_of-r[4]).days for r in sl
  if r[3]>0 and is_late_date(r[4],as_of) and _inv_chase(r[0])=="on"),default=0)
  c_badges=[]if money_unv else list(dict.fromkeys(
  _inv_chase_info(r[0])[1]for r in sl if r[3]>0 and _inv_chase_info(r[0])[1]))
  dtg=(f"{od} days overdue" if od else(c_badges[0]if c_badges else(
  "Written off" if wo_ok else("Credited" if is_credited else("Paid" if ipd else "")))))
  if juv:
   if ukp:mchip="Unverified (paid at last check)"
   elif lod is not None and lod>0:mchip=f"Unverified (last good {fm(lod)})"
   else:mchip="Money unverified"
  elif has_pend_ref:mchip="Refund pending credit"
  elif wo_ok:mchip="Written off"
  elif is_credited:mchip="Credited"
  elif ipd:mchip="Paid"
  elif ot>0:
   ps_ot=fm(ot)[:-3]if fm(ot).endswith(".00")else fm(ot)
   mchip=f"{ps_ot} progress owing" if has_prog_unp else f"{fm(ot)} owing"
  elif has_bad_inv:mchip="Amount unverified"
  elif has_prog_paid:mchip="Progress claim paid"
  elif has_uk_paid:mchip="Invoice paid"
  elif has_dep_paid:mchip="Deposit in"
  elif nc_ok:mchip="No charge"
  else:mchip=""
  if((not money_unv)and(not ipd)and(not is_credited)and(not has_fin_inv)
  and(not has_bad_fin)and(not has_bad_inv)):
   if dfa>0:uchip=f"{fm(dfa)} draft, not sent"
   elif stb is not None and stb>0 and(has_dep_paid or has_prog or done):
    uchip=f"{fm(stb)} to bill"
   else:uchip=""
  else:
   uchip=""
  ns,nd_d=j.get("next_step")or "None",pd(j.get("next_step_due"))
  ndue,ndue_s=fd(nd_d),fds(nd_d)
  st_lbl,fn_lbl=fd(pd(j.get("start_date"))),fd(pd(j.get("finish_date")))
  act_fn_lbl=fd(pd(j.get("finished_on")))
  wrows=[{"id":w.get("wait_id",""),"wait":clean_txt(w.get("wait","")),
  "who":w.get("who",""),"expectedBy":fd(pd(w.get("expected_by")))}
  for w in wjob.get(jid,[])]
  waits=[w["wait"]for w in wrows]
  wt="; ".join(waits)or "none"
  mis="Unverified" if((juv and inv_unv)or(has_bad_inv and not juv))else ms(it)
  mps="Unverified" if juv else ms(pt)
  mos="Unverified" if(juv or has_bad_inv)else ms(ot)
  money_s=(f"Sent invoiced {fms(mis)}, Received {fms(mps)}"
  +(f", Credits -{fm(ct)}" if(ct>0 and not juv)else "")
  +f", Sent owing {fms(mos)}")
  if juv and lod is not None:money_s+=f" (last good {lds}: {fm(lod)} owing)"
  c_st=stage_for(col,lcols,j)
  p_dn=ipd or(c_st in("paid","done")and ot==0)
  fin_ok=("done"in(c_st,lc(j,"stage_key"),stage_for(orig_col,lcols,j))
  or(c_st=="paid"and p_dn and done))
  late_w=(not p_dn)and any(is_late_date(pd(w.get("expected_by")),as_of)for w in wjob.get(jid,[]))
  blocked=j.get("blocked")=="yes"
  se_d=_stage_entered(j)
  days_in_stage=(as_of-se_d).days if(se_d and as_of>=se_d)else None
  col_row,stuck_days,stuck_rule=_col_meta(col,lcols,j)
  sr_low=stuck_rule.lower()
  vague_ns=_is_vague_next(j.get("next_step"))
  nns_hit=not fin_ok and((not j.get("next_step"))or("no next step" in sr_low and vague_ns))
  if nns_hit:nns_j.append(j)
  nbk,sd_f=nxt_v.get(jid),pd(j.get("start_date"))
  stage_stuck=bool(stuck_days>0 and days_in_stage is not None and days_in_stage>=stuck_days
  and not nbk and not(sd_f and sd_f>as_of and not done))
  stage_act=_stage_action_due(col_row,col,stuck_rule,j.get("next_step")or "",ndue)
  stage_rs=[]
  if stage_stuck:
   rs_part=f", rule: {stuck_rule}" if stuck_rule else ""
   stage_rs.append(
   f"In {col} {plur(days_in_stage,'day')} "
   f"(threshold {plur(stuck_days,'day')}{rs_part}) - action due: {stage_act}")
  elif not fin_ok and "no next step" in sr_low and vague_ns and j.get("next_step"):
   th_s=f" (threshold {plur(stuck_days,'day')})" if stuck_days>0 else ""
   stage_rs.append(
   f"Column rule '{stuck_rule}'{th_s} - vague next step '{j.get('next_step')}', "
   f"action due: {stage_act}")
  job_ood=[x for x in ood_by_job.get(jid,[])if not(p_dn and x[3].startswith("Wait:"))]
  ood_rs=[_ood_lbl(dl,desc,ons)for dl,_oj,_ocl,desc,ons,_dt in job_ood]
  has_inv_ood=any(desc.startswith("Invoice ")and dl>=od
  for dl,_oj,_ocl,desc,_ons,_dt in job_ood)
  stuck_rs=(([f"{od} days overdue"]if od>0 and not has_inv_ood else[])
  +(["Blocked"]if blocked else[])
  +(["No next step"]if nns_hit and not stage_rs else[])
  +(["Cold quote"]if jid in cold_j else[])
  +(["Late wait"]if late_w and not job_ood else[])
  +ood_rs+stage_rs)
  stuck=bool(stuck_rs)
  invs=[]
  j_live_invs=[r[0]for r in sl]
  j_tax_docs=(j_live_invs if j_live_invs
  else[q for q in t["quotes"]if q.get("job_id")==jid
  and lc(q,"status")not in("superseded","lost","expired")])
  jm_sfx,jm_hdg,jm_per,jm_note=_docs_tax_meta(j_tax_docs,gst_on,tnm,
  noun="invoice" if j_live_invs else "quote",is_quote=not j_live_invs)
  j_itrs={_doc_tax_state(r[0],gst_on)for r in all_invs if not is_credit(r[0])and r[6]!="cancelled"}
  j_mix=len(j_itrs)>1 or jm_per
  for inv,tot,pdn,ow,due,iidx,ist,rid,cr_v,bdt,rrs,is_rest,bdisp,hrf_v in all_invs:
   st=inv.get("status","")
   is_d=ist=="draft"
   is_rev=ist=="review"
   is_cr=is_credit(inv)
   inv_cred_full=(not is_cr)and ist=="live" and tot>0 and cr_v>=tot and pdn<=0
   lbl_st="Draft, not sent" if is_d else(
   f"Needs review ({st or 'blank'})" if is_rev else(
   f"{st} (restored)" if is_rest else("Credited" if inv_cred_full else st)))
   i_unv=money_unv and ist=="live" and not is_cr
   lg_i_rec=lim.get(rid)if(i_unv and lhr)else None
   unv_lbl=""
   if i_unv:
    if lg_i_rec:
     unv_lbl=(f"unverified - last good {last_good.get('checkedAt','')}: "
     f"owing {fms(lg_i_rec.get('owing','0.00'))}")
    else:unv_lbl="unverified - individual balance unavailable"
   cf_disp=_inv_display_id(_credit_for(inv),inv_by_rid,inv_by_id,jid)if is_cr else ""
   sep_l=_inv_sep_lbl(inv)if not is_cr else ""
   i_tl=_doc_tax_lbl(inv,gst_on,force_gst=j_mix)
   ch_m,ch_l,ch_a,ch_u,ch_n=_inv_chase_info(inv)
   ch_ex=({"chase":ch_m,"chaseLabel":ch_l,"chaseAmount":ch_a,
   "chaseUntil":fd(ch_u),"chaseNote":ch_n}if(ch_m!="on" and not is_cr and not is_d)else{})
   invs.append({
   "id":inv.get("invoice_id",""),**({"label":sep_l}if sep_l else{}),
   "kind":inv.get("kind","")or "invoice",
   "status":st,"statusLabel":lbl_st,"rowId":rid,
   **({"taxLabel":i_tl}if i_tl else{}),
   "isDraft":is_d,"needsReview":is_rev,
   **({"isCredit":True,"creditFor":cf_disp}if is_cr else{}),
   "credits":ms(cr_v),**({"credited":ms(cr_v)}if cr_v>0 else{}),
   "badTotal":bdt,"rawTotal":(inv.get("total_inc_gst")or "").strip()if bdt else "",
   "badTotalDisplay":bdisp if bdt else "","unverified":i_unv,"unvLabel":unv_lbl,
   "reason":inv_reason(inv,dmap)if is_d else(rrs if is_rev else ""),
   "total":ms(tot),"paid":"Unverified" if i_unv else ms(pdn),
   "owing":"Unverified" if(i_unv or bdt)else ms(D(0)if(ist!="live" or is_cr)else ow),
   "due":fd(due),"sentOn":fd(pd(inv.get("sent_on"))),
   "sentHow":inv.get("sent_how",""),**ch_ex,
   })
  df_in=[x for x in invs if x["isDraft"]]
  has_draft_inv=any(not x.get("isCredit")for x in df_in)
  cr_dl=[_cdl(x["id"],x["total"])for x in df_in if x.get("isCredit")]
  pays,seen_p=[],set()
  for inv,_t,_p,_o,_d,iidx,_ist,*_rest in all_invs:
   if iidx<0:continue
   iid=_inv_tag(inv)
   for pidx,p,pr,a in pbi_idx.get(iidx,[]):
    if(pidx,iidx)in seen_p:continue
    seen_p.add((pidx,iidx))
    if PRIV_RE.search(p.get("notes")or ""):
     chk.append(f"Private or sensitive wording in Payment {p.get('payment_id')or '?'}")
    pays.append({
    "id":p.get("payment_id","")or f"P-{pidx+1}","invoiceId":iid,
    "amount":ms(a),"receivedOn":fd(pr),"howKnown":p.get("how_known",""),
    "notes":_clean_owner_notes(p.get("notes",""),a<0),
    })
  j_rrs,j_se=rec_by_job.get(jid,[]),split_err_j.get(jid,[])
  rc_s=(
  ms(sum((dec_strict(r.get("amount")or r.get("total_inc_gst"))or D(0)for r in j_rrs),D(0)))
  if j_rrs else("" if j_se else j.get("costs_inc_gst","")))
  lc_s=j.get("labour_cost_inc_gst","")
  lsrc_s=j.get("labour_cost_source","")
  ac_s="" if(j_se and not j_rrs and not lc_s)else j.get("actual_cost_inc_gst","")
  j_lbl_plain=f"{cl} ({stitle})" if(cl and stitle)else(cl or stitle or jid)
  ahv=[v for v in vjob.get(jid,[])if(v.get("xn")or "").startswith("after")
  and v.get("status")!="cancelled"]
  t_info,t_hr_rows,t_lc_rows,lc_s,lsrc_s,ac_s=build_job_time(
  ts_by_job.get(jid,[]),pmap,lc_s,lsrc_s,rc_s,ac_s,jid,j_lbl_plain,chk,
  {_p_iso(v[k])for v in ahv for k in("start","end")if v.get(k)})
  lsrc_lbl=fmt_lsrc(lsrc_s,t_info)
  (rc_s,lc_s,ac_s,c_part,c_miss,c_mm,typed_ac,r_lines,ac_lines,c_msgs)=_job_cost_info(
  jid,j,j_rrs,lc_ov=lc_s,lsrc_ov=lsrc_lbl,ac_ov=ac_s,split_errs=j_se)
  for cm in c_msgs:chk.append(cm)
  wh_s=why_here(j,col,lcols,sl,all_invs,qlist,ipd,done,od,st_lbl,
  has_prog_paid,stb,unv=juv,unv_what=unv_what,unv_paid=ukp,
  is_credited=is_credited,lg_ow=lod,inv_unv=bool(inv_unv),
  bad_fin=has_bad_fin,bad_paid=has_bad_paid,pend_ref=has_pend_ref,
  q_dec=q_dec,prog_unp=has_prog_unp,c_badges=c_badges,
  ovr=_closed_why(nci if nc_ok else None,wol if wo_ok else[]))
  wh_s,stg_n=_between(wh_s,nbk,jid in past_v,stage_for(col,lcols,j),done)
  eye=needs_eye(j,orig_col,col,lcols,sl,invs,ipd_s,done,
  as_of,held_shared.get(jid),juv,unv_what=unv_what,inv_unv=bool(inv_unv),
  held_al=held_alloc.get(jid),is_credited=is_credited or wo_ok,
  bad_fin=has_bad_fin,pend_ref=pend_refs,q_dec=q_dec,bms=bms,stb=stb)
  if nc_ok:eye=[x for x in eye if not x.startswith("Finished, no final invoice")]
  if c_msgs or split_err_j.get(jid)or vclash_by_job.get(jid):
   eye=list(dict.fromkeys(eye+c_msgs+split_err_j.get(jid,[])+vclash_by_job.get(jid,[])))
  j_ht=htj.get(jid,[])
  for ht_item in j_ht:
   if ht_item["title"]not in eye:eye.append(ht_item["title"])
  fflags=(([f"{od} days overdue"]if od>0 else[])
  +c_badges
  +(["Blocked"]if blocked else[])
  +(["Stuck"]if stuck and not blocked and not od else[])
  +(["Needs your eye"]if eye else[])
  +(["Draft invoice waiting"]if has_draft_inv else[])+cr_dl)
  ha_app,ha_ref,_ha_urls=clean_home_app_fields(j)
  ha_url,ha_lbl,ha_txt,ha_strip=resolve_home_app_link(
  j,connections=t["connections"],settings=sm)
  ha_ref=_eff_home_ref(ha_app,ha_ref,stored_home_job_id(j,ha_app,ha_ref,raw_notes))
  cnote=_crew_note(j)
  notes_full=_clean_owner_notes(_strip_e1_notes(strip_home_notes(raw_notes,ha_strip)))
  f_url=job_files_url(j,chk)
  eye_ex,prog_ex=dedup_status(wh_s,eye,j.get("progress_note",""))
  rec={
  "id":jid,"title":ti,"shortTitle":stitle,"client":cl,
  "clientPhone":c_ph,"clientEmail":c_em,"clientContact":c_ct,
  "siteAddress":addr,"homeApp":ha_app,
  "homeAppRef":ha_ref,
  "homeAppText":ha_txt,
  "homeAppUrl":ha_url,
  "homeAppLinkLabel":ha_lbl,
  "cardType":j.get("card_type",""),
  "jobType":j.get("job_type",""),"lane":jlane,"isCallout":is_callout_job(j),
  "column":(lane_dcol.get((jlane,col))
  or(dcol_sk.get(stage_for(col,lcols,j))if stage_for(col,lcols,j)else None)
  or dcol_nm.get(col.strip().lower())or col),
  "sheetColumn":orig_col,"start":st_lbl,"finish":fn_lbl,
  "finishedOn":act_fn_lbl,"claimSchedule":j.get("claim_schedule",""),
  "stillToBill":"" if stb is None else ms(stb),
  "progressClaimPaid":has_prog_paid,
  "depositPaid":has_dep_paid,
  "unbilledChip":uchip,"costPartial":c_part,"costMissing":c_miss,
  "costMismatch":c_mm,"typedActualCost":typed_ac,
  "lastGoodOwing":los,"lastGoodDate":lds,
  "progress":pl,"progressShort":ps,"progressN":n,"progressM":m,
  "pct":pct,"done":done,"paid":ipd_s,
  "moneyChip":mchip,"hasDraftInvoice":has_draft_inv,"crDrafts":cr_dl,"faceFlags":fflags,
  **({"chaseBadges":c_badges}if c_badges else{}),
  "paidMark":j.get("paid_mark",""),
  "progressNote":j.get("progress_note",""),
  "overdueDays":od,"dateTag":dtg,
  "whyHere":wh_s,"needsEye":eye,
  "eyeExtra":eye_ex,"progressNoteExtra":prog_ex,
  "nextStep":ns,"nextDue":ndue,"nextDueShort":ndue_s,"waits":waits,
  "waitRows":wrows,"blocked":blocked,"stuck":stuck,
  "stageEnteredOn":fd(se_d)if se_d else "",
  "daysInStage":days_in_stage,"stuckAfterDays":stuck_days,
  "stuckRule":stuck_rule,"stageStuck":stage_stuck,"stuckReasons":stuck_rs,
  "thisWeek":jid in week_jobs,
  "notes":notes_full,**({"crewNote":cnote}if cnote else{}),
  "notNeeded":j.get("not_needed",""),
  **({"noCharge":nci[0],"linkedJob":nci[1]}if nc_ok else{}),**({"stageNote":stg_n}if stg_n else{}),
  **({"writtenOff":ms(sum((x[1]for x in wol),D(0)))}if wo_ok else{}),
  "openChecks":j.get("open_checks",""),
  "quoted":ms(agt)if agt is not None else j.get("quoted_inc_gst",""),
  "estCost":j.get("estimated_cost_inc_gst",""),
  "receiptsCost":rc_s,"labourCost":lc_s,
  "labourSource":lsrc_s,"labourSourceLabel":lsrc_lbl,
  "actualCost":ac_s,
  "created":j.get("created",""),"updated":j.get("updated",""),
  "status":j.get("status",""),"jobFilesUrl":f_url,
  "money":{"invoiced":mis,"paid":mps,
  **({"credited":ms(ct)}if ct>0 and not juv else{}),
  "owing":mos},
  "moneyTaxSuffix":jm_sfx,
  "moneyHeadingTax":jm_hdg,
  "bIds":{},"refs":{},"quotes":qlist,
  "invoices":invs,"payments":pays,
  **({"visits":vjob.get(jid,[])}if hvs else{}),
  **({"afterHours":"After hours: "+", ".join(re.sub(r" 20\d\d","",v["start"])for v in ahv)}
  if ahv else{}),
  **({"hoursTotal":t_info["totalHours"],"time":t_info}if t_info else{}),
  **({"heldTime":j_ht}if j_ht else{}),
  }
  jobs.append(rec)
  jextra[jid]=(sl,all_invs,it,pt,ot,dsteps,rsteps,ssteps,stuck_rs,
  stb,q_dec,dfi,dfa,t_info,t_hr_rows,t_lc_rows,juv,lji,r_lines,ac_lines,
  strc,agr,hvx,jm_sfx,jm_hdg,jm_per,jm_note,se_d,days_in_stage,stuck_days,stuck_rule,
  stage_stuck,stage_act)
  ckey=rec["column"]
  byc_j.setdefault(ckey,[]).append((rec,money_s,wt))
 fni_j=[]
 if not inv_unv:
  for j in act:
   if not is_fin(j,as_of):continue
   jid=j.get("job_id","")
   if no_charge_info(j):continue
   sl_j=jextra[jid][0]
   qd_j=dec(j.get("quoted_inc_gst"))
   if any(is_final(r[0],r[2],qd_j)for r in ijob.get(jid,[])):continue
   if any(r[9]and not is_credit(r[0])for r in ijob.get(jid,[])):continue
   h_uk=any(_c_uk(r[0],r[2],qd_j)for r in sl_j)
   if h_uk and(jextra[jid][9]is None or jextra[jid][9]<=0):continue
   fni_j.append(j)
 fni=len(fni_j)
 jrec_map={r["id"]:r for r in jobs}
 seen_ck={x[0]for x in col_defs}
 for ckey in byc_j:
  if ckey not in seen_ck:
   seen_ck.add(ckey)
   col_defs.append((ckey,"main",ckey,""))
   chk.append(f"Jobs column '{ckey}' unknown")
 bds,border={},[]
 up_sfx,_up_h,up_per,up_note=_docs_tax_meta([r[0]for r in unpaid],gst_on,tnm)
 upr=[]
 for inv,tot,pdn,ow,due,iidx,_ist,_rid,cr_v,*_rest in unpaid:
  jid=inv.get("job_id","")
  cl,st=jmeta(jid)
  iid=inv.get("invoice_id","")
  itag=_inv_tag(inv)
  cr_s=f", Credit {fm(cr_v)}" if cr_v>0 else ""
  itl=_doc_tax_lbl(inv,gst_on,force_gst=up_per)if up_per else ""
  tx_s=f"{itl} | " if itl else ""
  upr.append({
  "id":iid,"label":f"{cl} | {jid} {st} | {itag}",
  "detail":f"{tx_s}Due {fd(due)or 'not set'} | Total {fm(tot)}, Received {fm(pdn)}{cr_s}",
  "amount":ms(ow),**({"co":True}if is_co_jid(jid)else{}),
  })
 unv_sent_x=[{"id":iv.get("invoice_id",""),
 "label":f"{jmeta(iv.get('job_id',''))[0]} | {iv.get('job_id','')} "
 f"{jmeta(iv.get('job_id',''))[1]} | {_inv_tag(iv)}",
 "detail":f"{bd} - confirm the total",
 **({"co":True}if is_co_jid(iv.get("job_id",""))else{})}
 for iv,*_,bd,_h in unv_sent]
 us_lbl=f"{plur(len(unv_sent),'sent invoice')} unverified" if unv_sent else ""
 us_nt=f"Plus {us_lbl} - confirm total to include." if us_lbl else ""
 fni_rows,fni_amt_rows=[],[]
 for j in fni_j:
  jid=j.get("job_id","")
  jr=jrec_map[jid]
  amt=jextra[jid][9]or D(0)
  fni_rows.append({"id":jid,"label":f"{jid} | {jr['client']} | {jr['shortTitle']}",
  "detail":jr["whyHere"]})
  fni_amt_rows.append({"id":jid,"label":f"{jid} | {jr['client']} | {jr['shortTitle']}",
  "detail":jr["whyHere"],"amount":ms(amt)})
 fnu=sum((dec(r["amount"])or D(0)for r in fni_amt_rows),D(0))
 stuck_rows=[]
 for jr in jobs:
  if jr["stuck"]:
   srs=", ".join(jextra[jr["id"]][8])
   stuck_rows.append({"id":jr["id"],
   "label":f"{jr['id']} | {jr['client']} | {jr['shortTitle']}",
   "detail":f"{jr['column']} | Next: {jr['nextStep']} | {srs}"})
 arch_j={j.get("job_id","")for j in t["jobs"]if is_board_archived(j)}-{""}
 def _pay_rows(pl):
  mpay_rows,wpay_invs=[],[]
  for pidx,p,pr,a,iid in pl:
   pid=p.get("payment_id","")or f"P-{pidx+1}"
   als=abp.get(pid,[])
   p_invs=[]
   if als:
    cl_l,jb_l,iv_l,co_a=[],[],[],False
    for al in als:
     tix=_resolve_target((al.get("invoice_row_id")or "").strip(),
     (al.get("invoice_id")or "").strip(),(al.get("job_id")or "").strip(),
     inv_by_rid,inv_by_id,no_cred=True)
     tv=t["invoices"][tix]if tix is not None else None
     if tv:p_invs.append(tv)
     aj=(tv.get("job_id","")if tv else "")or(al.get("job_id")or "")
     if is_co_jid(aj):co_a=True
     ai=(_inv_tag(tv)if tv else "")or(al.get("invoice_id")or "")
     ac,ast=jmeta(aj)if aj else("","")
     if ac and ac!="Unknown client" and ac not in cl_l:cl_l.append(ac)
     jt="archived job" if aj in arch_j else f"{aj} {ast}".strip()
     if jt and jt not in jb_l:jb_l.append(jt)
     if ai and ai not in iv_l:iv_l.append(ai)
    lbl=" | ".join(x for x in(fd(pr),", ".join(cl_l)or "Unknown client",
    ", ".join(jb_l),", ".join(iv_l))if x)
   else:
    p_rid=_pay_rid(p)
    if not p_rid and iid:
     mm=MATCH_RE.search(p.get("notes")or "")
     p_rid=mm.group(1)if mm else ""
    tix=_resolve_target(p_rid,iid,"",inv_by_rid,inv_by_id,no_cred=True)if(p_rid or iid)else None
    tv=t["invoices"][tix]if tix is not None else None
    if tv:p_invs.append(tv)
    jid=p.get("job_id","")or(tv.get("job_id","")if tv else "")or inv_jm.get(iid,"")
    co_a=is_co_jid(jid)
    iid_s=(_inv_tag(tv)if tv else "")or iid
    cl,st=jmeta(jid)
    lbl=f"{fd(pr)} | {cl} | "+("archived job" if jid in arch_j else f"{jid} {st}")+f" | {iid_s}"
   wpay_invs.extend(p_invs if p_invs else[{"status":"sent"}])
   det=f"Payment {pid}"+(f" ({p['how_known']})" if p.get("how_known")else "")
   pnc=_clean_owner_notes(p.get("notes",""),a<0)
   if pnc:det+=f" - {pnc}"
   mpay_rows.append({"id":pid,"label":lbl,"detail":det,"amount":ms(a),
   **({"co":True}if co_a else{})})
  return mpay_rows,wpay_invs
 mpay_rows,wpay_invs=_pay_rows(wpays)
 mp_sfx,_mp_h,_mp_p,mp_note=_docs_tax_meta(wpay_invs,gst_on,tnm,noun="payment")
 wk_win=f"Payments received this week, {wk_range}, as of {ref_at}"
 unv_rows=[
 {"label":unv_d or unv_rsn,"detail":unv_a},
 {"label":lg_sum,"detail":f"Last good totals kept until {unv_what} check is complete"},
 ]if money_unv else[]
 unv_msg=f"Money unverified - totals withheld until {unv_what} export is complete"
 if money_unv:
  r_ui=add_bd(bds,border,"hl:unpaid_invoices","unverified","Unpaid invoices",
  "Unverified","Unverified",unv_rows,unv_msg,window=f"As of {ref_at}")
  r_uo=None
 else:
  up_tn=f", {up_note}" if up_note else ""
  r_ui=add_bd(bds,border,"hl:unpaid_invoices","count","Unpaid invoices",
  str(len(unpaid)),str(len(unpaid)),upr,
  f"Total: {plur(len(unpaid),'unpaid invoice')} ({fm(upa)} owing{up_sfx}{up_tn})"
  +(f"; plus {us_lbl}" if us_lbl else ""),
  window=f"Sent unpaid invoices as of {ref_at}",extra=unv_sent_x,
  money_total=ms(upa),note=us_nt)
  r_uo=add_bd(bds,border,"hl:unpaid_owing","money","Unpaid invoices owing",
  fm(upa),ms(upa),upr,
  f"Total owing: {fm(upa)}{up_sfx} ({plur(len(unpaid),'unpaid invoice')}{up_tn})"
  +(f"; plus {us_lbl}" if us_lbl else ""),
  window=f"Owing balance on sent unpaid invoices as of {ref_at}",
  extra=unv_sent_x,note=us_nt)if unpaid else None
 if inv_unv:
  r_fni=add_bd(bds,border,"hl:finished_not_invoiced","unverified",
  "Finished, not invoiced","Unverified","Unverified",unv_rows,
  f"Money unverified - billing held until {unv_what} check is complete",
  window=f"As of {ref_at}")
  r_fni_amt=None
 else:
  r_fni=add_bd(bds,border,"hl:finished_not_invoiced","count",
  "Finished, not invoiced",str(fni),str(fni),fni_rows,
  f"Total: {plur(fni,'job')}"
  +(f" ({fm(fnu)} to bill{tsfx})" if fnu>0 else ""),
  window=f"Active finished jobs with no sent final invoice as of {ref_at}")
  r_fni_amt=add_bd(bds,border,"hl:finished_not_invoiced_amt","money",
  "Finished, not invoiced (still to bill)",fm(fnu),ms(fnu),
  fni_amt_rows,
  f"Total unbilled: {fm(fnu)}{tsfx} ({plur(fni,'job')})",
  window=f"Unbilled amount on finished jobs as of {ref_at}")if(
  fni>0 and fnu>0)else None
 ods=len(stuck_rows)
 r_os=add_bd(bds,border,"hl:overdue_stuck","count","Overdue or stuck",
 str(ods),str(ods),stuck_rows,
 f"Total: {plur(ods,'job')}",
 window=f"Active stuck or overdue jobs as of {ref_at}")
 d7_win=f"Payments received last 7 days, {fd(d7_s)} to {fd(as_of)}, as of {ref_at}"
 if money_unv:
  r_m7=add_bd(bds,border,"hl:money_in_7d","unverified","Money in (last 7 days)",
  "Unverified","Unverified",unv_rows,unv_msg,window=d7_win)
  r_mi=None
 else:
  p7_rows,p7_invs=_pay_rows(p7)
  p7_sfx,_p7_h,_p7_p,p7_note=_docs_tax_meta(p7_invs,gst_on,tnm,noun="payment")
  p7_tn=f", {p7_note}" if p7_note else ""
  r_m7=add_bd(bds,border,"hl:money_in_7d","money","Money in (last 7 days)",
  fm(m7),ms(m7),p7_rows,
  f"Total received: {fm(m7)}{p7_sfx} ({plur(len(p7_rows),'payment')}{p7_tn})",
  window=d7_win)
  mp_tn=f", {mp_note}" if mp_note else ""
  r_mi=add_bd(bds,border,"hl:money_in","money","Money in (this week)",
  fm(mwk),ms(mwk),mpay_rows,
  f"Total received: {fm(mwk)}{mp_sfx} ({plur(len(mpay_rows),'payment')}{mp_tn})",
  window=wk_win)
 # Bills the owner said are due (stated, not paid: Money snapshot rows) with their
 # due dates, overdue ones flagged, and the next 30 days: money owed to you against bills due.
 bills,b_tot,b_od=[],D(0),0
 sb=[{"line_id":r["receipt_id"],"amount":r["owing_inc_gst"],"note":"due "+r["due_date"],"ref":
 r["supplier"]+": "+short_title(all_jm.get(r["job_id"],{}).get("title")or "overheads")}
 for r in rec_rows if lc(r,"kind")=="bill" and(dec(r.get("owing_inc_gst"))or 0)>0]
 for r in ms_rows+sb:
  if r not in sb and(lc(r,"source")!="sheet" or lc(r,"kind")!="overhead"
  or not _is_stated_oh(r)):continue
  if(r.get("line_id")or "").upper().startswith("SAMPLE"):continue
  ba=dec(r.get("amount"))or D(0);bd_=_bill_due(r,as_of.year)
  dd=(bd_-as_of).days if bd_ else None
  b_tot+=ba;b_od+=1 if(dd is not None and dd<0)else 0
  bills.append((bd_ or dt.date.max,r.get("ref")or "Bill",ba,dd,r))
 bills.sort(key=lambda x:(x[0],x[1]))
 cash_to=as_of+dt.timedelta(days=30)
 bill_g=[]
 if bills:
  b_rows,b_tr=[],[]
  for bd_,nm_,ba,dd,r in bills:
   lid=r.get("line_id")or nm_
   dl=("no due date" if dd is None else f"due {fds(bd_)}"
   +(f", {plur(-dd,'day')} overdue" if dd<0 else(" today" if dd==0 else f", in {plur(dd,'day')}")))
   nt=_clean_ms_note(re.sub(r"(?:^|;\s*)due 20\d\d-\d\d-\d\d(?=\s*(?:;|$))","",r.get("note")or ""))
   b_rows.append({"id":lid,"label":nm_,"detail":" | ".join(x for x in(dl,nt)if x),"amount":ms(ba)})
   bid=f"bill:{lid}"
   add_bd(bds,border,bid,"money",f"Bill to pay: {nm_}",fm(ba),ms(ba),[b_rows[-1]],
   f"{nm_}: {fm(ba)} ({dl})",window=f"Owner-told, not paid yet | As of {ref_at}")
   b_tr.append({"k":lid,"ti":nm_,"de":dl[0].upper()+dl[1:],"am":fm(ba),"mo":ms(ba),"bdId":bid,
   **({"bad":"Overdue"}if dd is not None and dd<0 else{})})
  add_bd(bds,border,"bills:all","money","Bills to pay (not paid yet)",fm(b_tot),ms(b_tot),b_rows,
  f"Total bills to pay: {fm(b_tot)} ({plur(len(b_rows),'bill')}"
  +(f", {b_od} overdue" if b_od else "")+")",window=f"Owner-told, not paid yet | As of {ref_at}",
  note="Cash going out, not in the cash-basis Money snapshot until paid.")
  ci=[x for x in unpaid if x[4]is None or x[4]<=cash_to]
  ci_t=sum((x[3]for x in ci),D(0))
  ci_od=[x for x in ci if x[4]and x[4]<as_of];ci_odt=sum((x[3]for x in ci_od),D(0))
  co=[x for x in bills if x[3]is not None and x[3]<=30]
  co_t=sum((x[2]for x in co),D(0));co_od=sum(1 for x in co if x[3]<0)
  ci_ids={x[0].get("invoice_id","")for x in ci}
  add_bd(bds,border,"cash:in","money",f"Owed to you, due by {fds(cash_to)}",fm(ci_t),ms(ci_t),
  [x for x in upr if x["id"]in ci_ids],f"Total owed to you: {fm(ci_t)} ("
  +plur(len(ci),"invoice")+(f", {fm(ci_odt)} already overdue" if ci_od else "")+")",
  window=f"Sent unpaid invoices due by {fds(cash_to)}, as of {ref_at}")
  add_bd(bds,border,"cash:out","money",f"Bills due by {fds(cash_to)}",fm(co_t),ms(co_t),
  [b_rows[bills.index(x)]for x in co],f"Total bills due: {fm(co_t)} ({plur(len(co),'bill')}"
  +(f", {co_od} overdue" if co_od else "")+")",window=f"Bills to pay due by {fds(cash_to)}, "
  f"as of {ref_at}")
  c_tr=[{"k":"in","ti":f"Owed to you, due by {fds(cash_to)}","de":plur(len(ci),"invoice")
  +(f", {fm(ci_odt)} already overdue" if ci_od else ""),"am":fm(ci_t),"mo":ms(ci_t),
  "bdId":"cash:in"},
  {"k":"out","ti":f"Bills due by {fds(cash_to)}","de":plur(len(co),"bill")
  +(f", {co_od} overdue" if co_od else ""),"am":fm(-co_t),"mo":ms(-co_t),"bdId":"cash:out"}]
  bill_g=[["m:bill",f"Bills to pay ({len(b_tr)})",b_tr],
  ["m:cash","Next 30 days: owed to you less bills due",c_tr]]
 # Retention held (never overdue): client side, then the subbie side under "You hold".
 rt_r=[]
 for sd in"client","subbie":
  rs=[(r,b)for r in t["retention"]for b in[dec(r.get("balance_inc_gst"))or 0]
  if b>0 and lc(r,"side")==sd]
  if rs and sd>"d":rt_r+=[{"k":"hold","ti":"You hold","am":fm(sum(b for _,b in rs))}]
  rt_r+=[{"k":r["retention_id"],"ti":short_title(all_jm.get(r["job_id"],{}).get("title")
  or r["job_id"])+f" ({r['party_name']})","de":(d:=pd(r["dlp_ends_on"]))and"due back "+fds(d)
  or"practical completion not set","am":fm(b),"mo":ms(b)}for r,b in rs]
 bill_g+=[["m:retention","Retention held",rt_r]]if rt_r else[]
 rems=_reminders(sdir,chk,as_of,ms_rows)
 pbc=_pb_changes(sdir,chk,read_tab(sdir,"activity",chk))
 ui_det=(f"Last good: {last_good.get('unpaidCount',0)} "
 f"({fm(dec(last_good.get('unpaidOwing'))or D(0))} owing)" if(money_unv and last_good)
 else(f"{unv_what} check incomplete - reminders held" if money_unv
 else(f"{fm(upa)} owing (+ {us_lbl})" if(unpaid and us_lbl)
 else(fm(upa)+" owing" if unpaid else us_lbl))))
 lg_mi=(last_good.get("moneyIn7d")if "moneyIn7d" in last_good
 else last_good.get("moneyInWeek"))if last_good else None
 mi_det=(f"Last good: {fm(dec(lg_mi)or D(0))}"
 if(money_unv and last_good)
 else(f"{unv_what} check incomplete" if money_unv else "last 7 days"))
 mi_x=({"more":{"text":f"this week so far {fm(mwk)}","breakdownId":"hl:money_in","ref":r_mi}}
 if r_mi else{})
 fni_det=("billing held until invoices check completes" if inv_unv
 else(f"{fm(fnu)} to bill" if r_fni_amt else ""))
 headlines=[
 {"key":"unpaid_invoices","label":"Unpaid invoices",
 "value":"Unverified" if money_unv else str(len(unpaid)),
 "detail":ui_det,"breakdownId":"hl:unpaid_invoices","ref":r_ui,
 **({"detailBreakdownId":"hl:unpaid_owing","detailRef":r_uo}if r_uo else{})},
 {"key":"finished_not_invoiced","label":"Finished, not invoiced",
 "value":"Unverified" if inv_unv else str(fni),"detail":fni_det,
 "breakdownId":"hl:finished_not_invoiced","ref":r_fni,
 **({"detailBreakdownId":"hl:finished_not_invoiced_amt","detailRef":r_fni_amt}
 if r_fni_amt else{})},
 {"key":"overdue_stuck","label":"Overdue or stuck",
 "value":str(ods),"detail":"",
 "breakdownId":"hl:overdue_stuck","ref":r_os},
 {"key":"money_in","label":"Money in",
 "value":"Unverified" if money_unv else fm(m7),"detail":mi_det,
 "breakdownId":"hl:money_in_7d","ref":r_m7,**mi_x},
 ]
 is_rm=lambda d:lc(d,"kind")in("reminder","payment_reminder")
 is_cd=lambda d:"credit" in lc(d,"kind")
 rm_lbl=lambda d:_rm_lbl(d,inv_by_id,pinv_idx,cr_inv_idx,jmeta)
 def _dl(d):
  if is_rm(d):return rm_lbl(d)
  if is_cd(d):return _crd(d,inv_by_id)
  j=d.get("job_id","");cl,st=jmeta(j)
  return f"{d.get('draft_id','')} | {j} {cl} | {st} ({d.get('kind','')} {d.get('ref','')})".strip()
 rdy=[]
 for d in ready_d:
  j,did,r=d.get("job_id",""),d.get("draft_id",""),d.get("ref","")
  rsn=_clean_owner_notes(d.get("reasons"))
  if is_cd(d):
   det=(f"{j} {jmeta(j)[0]}".strip()+(f" - {rsn}" if rsn else ""))or "Ready for your yes"
  else:
   det="Ready for your yes"+(f" - {rsn}" if rsn else "")
   dd=(min([x for k in r.split(",")for _,iv in inv_by_id.get(k.strip(),[])
   for x in[pd(iv.get("due_date"))]if x],default=None)or pd(d.get("due"))
   if is_rm(d)else pd(d.get("due")))
   if dd:det+=f" (due {fd(dd)})"
  rdy.append({"id":did,"label":_dl(d),"detail":det})
 bkr=[{"id":d.get("draft_id",""),"label":_dl(d),"detail":a}for d,a in blocked_d]
 cdr=[]
 for q in cold:
  jid=q.get("job_id","")
  cl,st=jmeta(jid)
  qid=q.get("quote_id","")
  cdr.append({"id":qid,"label":f"{qid} | {jid} {cl} | {st}",
  "detail":f"Sent {fd(pd(q.get('sent_on')))}, cold on {fd(pd(q.get('cold_on')))}",
  **({"co":True}if is_co_jid(jid)else{})})
 nns_rows=[{"id":j["job_id"],
 "label":f"{j['job_id']} | {jrec_map[j['job_id']]['client']} | "
 f"{jrec_map[j['job_id']]['shortTitle']}",
 "detail":f"{jrec_map[j['job_id']]['column']} | No next step set"}for j in nns_j]
 blk_rows=[{"id":j["job_id"],
 "label":f"{j['job_id']} | {jrec_map[j['job_id']]['client']} | "
 f"{jrec_map[j['job_id']]['shortTitle']}",
 "detail":f"{jrec_map[j['job_id']]['column']} | {jrec_map[j['job_id']]['whyHere']}"}
 for j in blk_j]
 uns_rows=[_uns_bd_row(c)for c in uns_c]
 tile_specs=[
 ("drafts_waiting","Ready for your yes",rdy,""),
 ("blocked_drafts","Blocked drafts",bkr,""),
 ("cold_quotes","Cold quotes",cdr,""),
 ("unpaid_invoices","Unpaid invoices",upr,ms(upa)),
 ("no_next_step","No next step",nns_rows,""),
 ("blocked","Blocked",blk_rows,""),
 ("finished_not_invoiced","Finished, not invoiced",fni_rows,""),
 ("unsorted","Unsorted files",uns_rows,""),
 ]
 tile_objs=[]
 for tkey,tlbl,trows,mtot in tile_specs:
  bid=f"tile:{tkey}"
  if(money_unv and tkey=="unpaid_invoices")or(inv_unv and tkey=="finished_not_invoiced"):
   tref=add_bd(bds,border,bid,"unverified",f"Stuck: {tlbl}","Unverified","Unverified",
   unv_rows,(f"Unverified - {lg_sum}" if last_good
   else f"Unverified - {unv_what} check incomplete"),
   window=f"As of {ref_at}")
   tile_objs.append({"key":tkey,"label":tlbl,"value":"Unverified",
   "breakdownId":bid,"ref":tref})
   continue
  tstr=f"Total: {plur(len(trows),'item')}"
  if mtot:
   t_tn=f", {up_note}" if up_note else ""
   tstr+=f" ({fm(dec(mtot))} owing{up_sfx}{t_tn})"
  tex=unv_sent_x if tkey=="unpaid_invoices" else None
  tnt=us_nt if tkey=="unpaid_invoices" else ""
  tref=add_bd(bds,border,bid,"count",f"Stuck: {tlbl}",str(len(trows)),
  str(len(trows)),trows,tstr,window=f"As of {ref_at}",extra=tex,
  money_total=mtot,note=tnt)
  tile_objs.append({"key":tkey,"label":tlbl,"value":len(trows),
  "breakdownId":bid,"ref":tref})
 wk_rows=[{**({"id":j}if j else{}),"label":f"{fd(d)} | {s}",
 "detail":"Overdue (this week)" if o else "This week"}for d,s,o,j in wk]
 wref=add_bd(bds,border,"week:items","count",f"This week ({wk_range})",str(len(wk)),
 str(len(wk)),wk_rows,f"Total: {plur(len(wk),'item')}",
 window=f"Items dated {wk_range}, as of {ref_at}")
 col_refs,col_bids={},{}
 for ckey,lnm,cn,_sk in col_defs:
  citems=byc_j.get(ckey,[])
  c_unv=any(r["money"]["owing"]=="Unverified" for r,_,_ in citems)
  c_inv=sum((dec(r["money"]["invoiced"])or D(0)for r,_,_ in citems),D(0))
  c_pd=sum((dec(r["money"]["paid"])or D(0)for r,_,_ in citems),D(0))
  c_ow=sum((dec(r["money"]["owing"])or D(0)for r,_,_ in citems),D(0))
  c_docs=[iv[0]for r,_,_ in citems for iv in jextra[r["id"]][0]]
  c_sfx,_c_h,_c_p,c_note=_docs_tax_meta(c_docs,gst_on,tnm)
  c_tn=f" ({c_note})" if c_note else ""
  crows=[{
  "id":r["id"],"label":f"{r['id']} | {r['client']} | {r['shortTitle']}",
  "detail":(
  f"Inv {fms(r['money']['invoiced'])} / Paid {fms(r['money']['paid'])} / "
  f"Owing {fms(r['money']['owing'])}"
  +(r["moneyTaxSuffix"]or(f" ({r['moneyHeadingTax']})" if r["moneyHeadingTax"]else ""))
  +f" | {r['whyHere']}"),
  **({}if r["money"]["owing"]=="Unverified" else{"amount":r["money"]["owing"]}),
  **({"co":True}if r["isCallout"]else{}),
  }for r,_,_ in citems]
  bid=f"col:{cn}"
  clbl=cn
  tot_s=(
  f"Total: {plur(len(citems),'job')} | Money unverified" if c_unv else
  f"Total: {plur(len(citems),'job')} | Inv {fm(c_inv)} / Paid {fm(c_pd)} / "
  f"Owing {fm(c_ow)}{c_sfx}{c_tn}")
  col_bids[ckey]=bid
  col_refs[ckey]=add_bd(bds,border,bid,"count",f"Column: {clbl}",str(len(citems)),
  str(len(citems)),crows,tot_s,
  window=f"Active jobs in {clbl} as of {ref_at}",
  money_total="" if c_unv else ms(c_ow))
 for ckey,_lnm,_cn,_sk in col_defs:
  for rec,_ms,_wt in byc_j.get(ckey,[]):
   jid=rec["id"]
   (sl,all_invs,it,pt,ot,dsteps,rsteps,ssteps,_srs,stb,q_dec,dfi,dfa,
   t_info,t_hr_rows,t_lc_rows,juv,lji,r_lines,ac_lines,
   strc,agr,hvx,jm_sfx,jm_hdg,jm_per,jm_note,se_d,days_in_stage,stuck_days,stuck_rule,
   stage_stuck,stage_act)=jextra[jid]
   u_tl=f"Unverified - {lg_sum}" if last_good else "Unverified - export incomplete"
   jm_tn=f", {jm_note}" if jm_note else ""
   sl_inv_rows=[]
   sl_ow_rows=[]
   for inv,tot,pdn,ow,due,iidx,_st,_rid,cr_v,_bt,_rr,_ir,_bd,hrf_v in sl:
    itl=_doc_tax_lbl(inv,gst_on,force_gst=jm_per)if jm_per else ""
    tx_l=f", {itl}" if itl else ""
    lbl_i=(f"{_inv_tag(inv)} ({inv.get('kind')or 'invoice'}, "
    f"{inv.get('status','')}{tx_l})")
    sl_inv_rows.append({"id":inv.get("invoice_id",""),"label":lbl_i,
    "detail":f"Due {fd(due)or 'not set'} | Received {fm(pdn)}, Sent owing {fm(ow)}",
    "amount":ms(tot)})
    sl_ow_rows.append({"id":inv.get("invoice_id",""),"label":lbl_i,
    "detail":f"Due {fd(due)or 'not set'} | Total {fm(tot)}, Received {fm(pdn)}"
    +(f", Credit {fm(cr_v)}" if cr_v>0 else "")
    +(f", Refund {fm(hrf_v)} held pending credit decision" if hrf_v>0 else ""),
    "amount":ms(ow)})
   sl_cr_rows=[]
   for inv,_t,_p,_o,_d,iidx,*_rest in sl:
    if iidx<0:continue
    tiid=_inv_tag(inv)
    for _cx,ci,camt in cr_by_inv_idx.get(iidx,[]):
     cid=ci.get("invoice_id","")
     cd_s=fds(pd(ci.get("sent_on")))if pd(ci.get("sent_on"))else ""
     sl_cr_rows.append({"id":cid,"label":f"Credit {cid} on {tiid}",
     "detail":cd_s,"amount":ms(camt)})
   cr_ctx=[{"label":f"{x['label']}: -{fms(x['amount'])}","detail":x["detail"]}
   for x in sl_cr_rows]
   sl_pay_rows,seen_sp=[],set()
   for inv,_t,_p,_o,_d,iidx,ist,_rid,_cr,bdt,*_rest in all_invs:
    if iidx<0 or iidx in seen_sp or is_credit(inv):continue
    if ist!="live" and not bdt:continue
    seen_sp.add(iidx)
    iid=_inv_tag(inv)
    for pidx,p,pr,a in pbi_idx.get(iidx,[]):
     pid=p.get("payment_id","")or f"P-{pidx+1}"
     det=p.get("how_known","")
     pnc=_clean_owner_notes(p.get("notes",""),a<0)
     if pnc:det+=(" - " if det else "")+pnc
     sl_pay_rows.append({"id":pid,
     "label":f"{pid} on {iid}"+(f" ({fd(pr)})" if pr else ""),
     "detail":det,"amount":ms(a)})
   _xt=lambda x:f"{x['id']} - {x['label']}" if x.get("label")else x["id"]
   non_sl_x=[{"label":(f"Credit note {_xt(x)} ({x['statusLabel']})"
   if x.get("isCredit")else f"{_xt(x)} ({x['kind']}, {x['statusLabel']})"),
   "detail":((f"{x['badTotalDisplay']} - confirm the total"
   if x.get("badTotal")else f"{fms(x['total'])} - not counted in invoiced/owing")
   +(f" ({x['reason']})" if x["reason"]else ""))}
   for x in rec["invoices"]if x["isDraft"]or x["status"]=="cancelled"
   or x.get("needsReview")]
   held_x=(
   [{"label":msg,"detail":"Held until payment is matched"}
   for _,msg in held_alloc.get(jid,[])]
   +[{"label":f"Held payment {pid} on shared {iid}",
   "detail":f"{fm(a)} - needs matching before applying"}
   for pid,iid,a,_pr in held_shared.get(jid,[])]
   )
   pay_ctx=[{"label":f"Payment {x['id']}: {fms(x['amount'])} on {x['invoiceId']}",
   "detail":x["receivedOn"]}for x in rec["payments"]]
   inv_ctx=[{"label":(f"Credit note {_xt(x)} ({x['statusLabel']}): "
   f"{fm(-abs(dec(x['total'])or D(0)))}"
   +(f" for {x['creditFor']}" if x.get("creditFor")else "")
   +(" (not sent)" if x["isDraft"]else "")
   if x.get("isCredit")else f"Invoice {_xt(x)} ({x['kind']}, {x['statusLabel']})"),
   "detail":(
   "" if x.get("isCredit")else(
   f"{x['badTotalDisplay']} (held for review)" if x.get("badTotal")else(
   f"Total {fms(x['total'])} (not sent)" if x["isDraft"]else
   f"Total {fms(x['total'])}, Received {fms(x['paid'])}, "
   f"Sent owing {fms(x['owing'])}")))}
   for x in rec["invoices"]]
   btr_rows=[{"id":x["id"],"label":f"{_xt(x)} ({x['kind']}, {x['status']or 'sent'})",
   "detail":f"{x['badTotalDisplay']} - confirm the real total"}
   for x in rec["invoices"]if x.get("badTotal")]
   if juv:
    jur=[{"label":unv_d or unv_rsn,"detail":unv_a}]+(
    [{"id":li.get("invoice_id",""),
    "label":f"Last good ({last_good.get('checkedAt','')}): "
    f"{li.get('invoice_id','')} ({li.get('kind')or 'invoice'})",
    "detail":f"Total {fms(li.get('total_inc_gst','0.00'))}, "
    f"Paid {fms(li.get('paid','0.00'))}, Owing {fms(li.get('owing','0.00'))}"}
    for li in lji]
    if lji else[{"label":"Individual balance unavailable until complete read succeeds",
    "detail":lg_sum}])
   aof_w,unv_s,rc_=f"As of {ref_at}","Unverified",rec["client"]
   ji_b,jp_b,jo_b=f"job:{jid}:invoiced",f"job:{jid}:paid",f"job:{jid}:owing"
   ji_t,jp_t=f"{jid} sent invoiced ({rc_})",f"{jid} received ({rc_})"
   jo_t=f"{jid} sent owing ({rc_})"
   btr_m="Amount unverified - confirm the real total for the sent/paid invoice"
   if(juv and inv_unv)or(btr_rows and not juv):
    r_ji=add_bd(bds,border,ji_b,"unverified",ji_t,unv_s,unv_s,
    jur if(juv and inv_unv)else btr_rows,u_tl if(juv and inv_unv)else btr_m,window=aof_w)
   else:
    r_ji=add_bd(bds,border,ji_b,"money",ji_t,fm(it),ms(it),sl_inv_rows,
    f"Total sent invoiced: {fm(it)}{jm_sfx} "
    f"({plur(len(sl_inv_rows),'sent/paid invoice')}{jm_tn})",
    window=f"Sent and paid invoices for {jid} as of {ref_at}",extra=non_sl_x+pay_ctx+held_x,
    note="Draft, cancelled and unconfirmed invoices are not counted in invoiced totals."
    if non_sl_x else "")
   prog_note=""
   if rec["progressClaimPaid"]:
    prog_note=(f"Progress claim paid only - {fm(stb)} still to bill."
    if stb else "Progress claim paid only - final invoice still to bill.")
    if rec["claimSchedule"]:prog_note+=f" Schedule: {rec['claimSchedule']}."
   elif rec["depositPaid"]:
    prog_note=(f"Deposit paid only - {fm(stb)} still to bill."
    if stb else "Deposit paid only - final invoice not sent yet.")
   if juv:
    r_jp=add_bd(bds,border,jp_b,"unverified",jp_t,unv_s,unv_s,jur,u_tl,window=aof_w)
    r_jo=add_bd(bds,border,jo_b,"unverified",jo_t,unv_s,unv_s,jur,
    f"Unverified - last good ({rec['lastGoodDate']}): {fms(rec['lastGoodOwing'])} owing"
    if rec["lastGoodOwing"]else u_tl,window=aof_w)
   else:
    r_jp=add_bd(bds,border,jp_b,"money",jp_t,fm(pt),ms(pt),sl_pay_rows,
    f"Total received: {fm(pt)}{jm_sfx} ({plur(len(sl_pay_rows),'payment')}{jm_tn})",
    window=f"Payments on sent/paid invoices for {jid} as of {ref_at}",
    extra=inv_ctx+held_x,note=prog_note)
    if btr_rows:
     r_jo=add_bd(bds,border,jo_b,"unverified",jo_t,unv_s,unv_s,btr_rows,btr_m,window=aof_w)
    else:
     r_jo=add_bd(bds,border,jo_b,"money",jo_t,fm(ot),ms(ot),sl_ow_rows,
     f"Total sent owing: {fm(ot)}{jm_sfx} ({plur(len(sl_ow_rows),'sent/paid invoice')}{jm_tn})",
     window=f"Owing balance on sent/paid invoices for {jid} as of {ref_at}",
     extra=pay_ctx+cr_ctx+non_sl_x+held_x,
     note="Draft, cancelled and unconfirmed invoices are not counted in owing totals."
     if non_sl_x else "")
   rec["bIds"].update({"invoiced":ji_b,"paid":jp_b,"owing":jo_b})
   rec["refs"].update({"invoiced":r_ji,"paid":r_jp,"owing":r_jo})
   if sl_cr_rows and not juv:
    ct_tot=sum((dec(x["amount"])for x in sl_cr_rows),D(0))
    r_jc=add_bd(bds,border,f"job:{jid}:credits","money",
    f"{jid} credits ({rec['client']})",fm(ct_tot),ms(ct_tot),sl_cr_rows,
    f"Total credits: {fm(ct_tot)}{jm_sfx} ({plur(len(sl_cr_rows),'credit')}{jm_tn})",
    window=f"Linked issued credits for {jid} as of {ref_at}")
    rec["bIds"]["credits"],rec["refs"]["credits"]=f"job:{jid}:credits",r_jc
   if stb is not None:
    if strc:
     stb_rows=strc
    elif q_dec and q_dec>it and q_dec-it==stb:
     stb_rows=[{"id":jid,"label":f"{jid} quoted total","amount":ms(q_dec)}]+[
     {"id":inv.get("invoice_id",""),
     "label":f"Less {_inv_tag(inv)} ({inv.get('kind')or 'invoice'})",
     "amount":ms(-tot)}for inv,tot,*_ in sl]
    else:
     stb_rows=[{"id":inv.get("invoice_id",""),
     "label":f"{inv.get('invoice_id','')} ({inv.get('kind')or 'final'}, draft)",
     "detail":"Draft, not sent","amount":ms(tot)}
     for inv,tot,*_ in dfi]
    r_stb=add_bd(bds,border,f"job:{jid}:still_to_bill","money",
    f"{jid} still to bill ({rec['client']})",fm(stb),ms(stb),stb_rows,
    f"Still to bill: {fm(stb)}{tsfx}",
    window=f"Quoted minus live billed invoices as of {ref_at}",
    extra=non_sl_x+hvx,
    note=f"Claim schedule: {rec['claimSchedule']}" if rec["claimSchedule"]else "")
    rec["bIds"]["still_to_bill"],rec["refs"]["still_to_bill"]=(
    f"job:{jid}:still_to_bill",r_stb)
   if rec["moneyChip"]:
    if juv or rec["moneyChip"].startswith(("Money unverified","Unverified")):
     mk="owing"
    elif rec["moneyChip"]=="Credited":
     mk="invoiced"
    elif(rec["paid"]or rec["progressClaimPaid"]or rec["depositPaid"]
    or rec["moneyChip"]=="Invoice paid"):
     mk="paid"
    else:
     mk="owing"
    rec["bIds"]["moneyChip"]=rec["bIds"][mk]
    rec["refs"]["moneyChip"]=rec["refs"][mk]
   if rec["unbilledChip"]:
    if dfa>0 and(stb is None or stb!=dfa):
     du_rows=[{"id":inv.get("invoice_id",""),
     "label":f"{inv.get('invoice_id','')} ({inv.get('kind')or 'final'}, draft)",
     "detail":inv_reason(inv,dmap)or "Draft, not sent","amount":ms(tot)}
     for inv,tot,*_ in dfi]
     r_du=add_bd(bds,border,f"job:{jid}:draft_unbilled","money",
     f"{jid} draft not sent ({rec['client']})",fm(dfa),ms(dfa),
     du_rows,f"Draft not sent: {fm(dfa)}{tsfx}",
     window=f"Unsent final draft invoices as of {ref_at}")
     rec["bIds"]["unbilledChip"],rec["refs"]["unbilledChip"]=(
     f"job:{jid}:draft_unbilled",r_du)
    else:
     rec["bIds"]["unbilledChip"]=rec["bIds"]["still_to_bill"]
     rec["refs"]["unbilledChip"]=rec["refs"]["still_to_bill"]
   p_rows=[{"id":s,"label":s,"detail":"Done"}for s in dsteps]
   p_ext=([{"label":s,"detail":rsn,"kind":"rem"}for s,rsn in rsteps]
   +[{"label":s,"detail":"Not needed (skipped)","kind":"skip"}for s in ssteps])
   r_pr=add_bd(bds,border,f"job:{jid}:progress","progress",
   f"{jid} progress ({rec['client']})",rec["progressShort"],
   f"{rec['progressN']}/{rec['progressM']}",p_rows,
   f"Done: {rec['progressN']} of {rec['progressM']} work steps ({rec['pct']}%)",
   window=f"Work steps in {rec['lane']} lane as of {ref_at}",
   extra=p_ext,note="Invoiced and Paid do not count as work steps.")
   rec["bIds"]["progress"]=f"job:{jid}:progress"
   rec["refs"]["progress"]=r_pr
   if rec["overdueDays"]>0:
    od_rows=[]
    for inv,tot,pdn,ow,due,*_rest in sl:
     if ow>0 and is_late_date(due,as_of) and _inv_chase(inv)=="on":
      dd=(as_of-due).days
      od_rows.append({"id":inv.get("invoice_id",""),"days":dd,
      "label":f"{inv.get('invoice_id','')} ({inv.get('kind')or 'invoice'}) "
      f"due {fd(due)}",
      "detail":f"{dd} days overdue as of {ref_at}","amount":ms(ow)})
    r_od=add_bd(bds,border,f"job:{jid}:overdue","max_days",
    f"{jid} overdue ({rec['client']})",f"{rec['overdueDays']} days overdue",
    str(rec["overdueDays"]),od_rows,
    f"Max overdue: {rec['overdueDays']} days as of {ref_at}",
    window=f"Overdue sent invoices for {jid} as of {ref_at}")
    rec["bIds"]["overdue"]=f"job:{jid}:overdue"
    rec["refs"]["overdue"]=r_od
   if stage_stuck and days_in_stage is not None and days_in_stage>0:
    rs_p=f", rule: {stuck_rule}" if stuck_rule else ""
    d_lbl=plur(days_in_stage,"day")
    th_lbl=plur(stuck_days,"day")
    sd_rows=[{"id":jid,"days":days_in_stage,
    "label":f"In {rec['column']} since {fd(se_d)} (threshold {th_lbl}{rs_p})",
    "detail":f"Action due: {stage_act}"}]
    r_sd=add_bd(bds,border,f"job:{jid}:stage_days","max_days",
    f"{jid} time in {rec['column']} ({rec['client']})",
    f"{d_lbl} in {rec['column']}",str(days_in_stage),sd_rows,
    f"In {rec['column']} {d_lbl} (threshold {th_lbl}{rs_p})",
    window=f"Stage entered {fd(se_d)}, as of {ref_at}")
    rec["bIds"]["stage_days"]=f"job:{jid}:stage_days"
    rec["refs"]["stage_days"]=r_sd
   if rec["quoted"]and dec(rec["quoted"])is not None:
    qd=dec(rec["quoted"])
    mq=next((qx for qx in reversed(rec["quotes"])
    if qx["total"]and dec(qx["total"])==qd),None)
    if agr and sum((dec(x["amount"])for x in agr),D(0))==qd:
     q_rows=agr
     q_ext=[]
    elif mq:
     q_rows=[{"id":mq["id"],
     "label":fmt_qhdr(mq),
     "detail":f"Sent {mq['sentOn']}" if mq["sentOn"]else "Recorded quote",
     "amount":ms(qd)}]
     q_ext=([{"label":"Line items still missing"}]if mq.get("linesMissing")
     else[{"label":fmt_qline(ln,ex_sfx)}for ln in mq["lines"]])
    else:
     q_rows=[{"id":jid,"label":f"{jid} quoted amount",
     "detail":"Recorded on job","amount":ms(qd)}]
     q_ext=[]
    q_tl=mq.get("taxLabel","")if mq else ""
    q_tsfx=(f" ({q_tl})" if(q_tl and q_tl!="inc GST")else tsfx)
    r_qt=add_bd(bds,border,f"job:{jid}:quoted","money",
    f"{jid} quoted ({rec['client']})",fm(qd),ms(qd),q_rows,
    f"Total quoted: {fm(qd)}{q_tsfx}",window=f"As of {ref_at}",extra=q_ext,
    note="Held until work starts - in Quoted, not yet in still to bill." if hvx else "")
    rec["bIds"]["quoted"],rec["refs"]["quoted"]=f"job:{jid}:quoted",r_qt
   ac_lbl=("Cost mismatch (summed)" if rec["costMismatch"]
   else("Recorded so far" if rec["costPartial"]else "Actual cost"))
   ac_note=(
   f"Mismatch: saved total cost is {fms(rec['typedActualCost'])}, not equal to summed "
   f"receipts plus labour ({fms(rec['actualCost'])}). "
   "Saved total is not presented as complete."
   if rec["costMismatch"]else(
   f"Partial cost - missing: {', '.join(rec['costMissing'])}. "
   "Not complete for price lessons." if rec["costPartial"]else ""))
   for fk,bk,lbl in(("estCost","est_cost","Estimated cost"),
   ("receiptsCost","receipts_cost","Receipts cost"),
   ("labourCost","labour_cost","Labour cost"),
   ("actualCost","actual_cost",ac_lbl)):
    if rec[fk]and dec(rec[fk])is not None:
     vd=dec(rec[fk])
     if bk=="receipts_cost" and r_lines:
      c_rows=r_lines
     elif bk=="actual_cost" and ac_lines and sum(
     (dec(x["amount"])for x in ac_lines),D(0))==vd:
      c_rows=ac_lines
     elif bk=="labour_cost" and t_lc_rows and sum(
     (dec(r["amount"])for r in t_lc_rows),D(0))==vd:
      c_rows=t_lc_rows
     else:
      det=(rec["labourSourceLabel"]
      if bk=="labour_cost" and rec.get("labourSourceLabel")else
      "Recorded on job")
      c_rows=[{"label":f"{jid} {lbl}","detail":det,"amount":ms(vd)}]
     c_tsfx="" if(bk=="labour_cost" or(bk=="actual_cost" and _lo(rec)))else tsfx
     rb=add_bd(bds,border,f"job:{jid}:{bk}","money",
     f"{jid} {lbl.lower()} ({rec['client']})",fm(vd),ms(vd),c_rows,
     f"Total {lbl.lower()}: {fm(vd)}{c_tsfx}",window=f"As of {ref_at}",
     note=ac_note if bk=="actual_cost" else "")
     rec["bIds"][bk],rec["refs"][bk]=f"job:{jid}:{bk}",rb
   if t_info and t_hr_rows:
    t_nt=" ".join(t_info["notes"])
    rh=add_bd(bds,border,f"job:{jid}:hours","hours",
    f"{jid} hours ({rec['client']})",t_info["totalLabel"],t_info["totalHours"],
    t_hr_rows,
    f"Total: {t_info['totalLabel']} ({len(t_hr_rows)} "
    f"{'entry' if len(t_hr_rows)==1 else 'entries'})",
    window=f"Recorded hours as of {ref_at}",note=t_nt)
    rec["bIds"]["hours"],rec["refs"]["hours"]=f"job:{jid}:hours",rh
   if want_snap:
    jp_o,jp_ir,jp_rr,jp_lr,jp_pr=_job_profit_calc(
    jid,all_jm.get(jid,{}),rev_all,rec_all,unconf_j,
    ts_by_job.get(jid,[]),pmap,gst_on,per="",has_rec=hrec,split_err=split_det_j,
    not_started=_not_started(all_jm.get(jid,{}),as_of),rmiss="receipts" in rec["costMissing"])
    if jp_o:
     tb_s=jp_o["taxBasis"]
     p_win=f"Cumulative job figures ({tb_s}) | As of {ref_at}"
     if jp_o.get("revUnverified"):
      jp_o["revenue"]="Unverified"
      ui_r=[{"id":x,"label":f"Invoice {x}","detail":"Total unverified - confirm total"}
      for x in jp_o.get("unvInvIds")or["invoice"]]
      r_pi=add_bd(bds,border,f"job:{jid}:profit_income","unverified",
      f"{jid} job income ({rec['client']}, {tb_s})","Unverified","Unverified",ui_r,
      "Invoice total unverified - confirm total",window=p_win)
     else:
      r_pi=add_bd(bds,border,f"job:{jid}:profit_income","money",
      f"{jid} job income ({rec['client']}, {tb_s})",
      fm(dec(jp_o["revenue"])),jp_o["revenue"],jp_ir,
      f"Total job income: {fm(dec(jp_o['revenue']))}",window=p_win)
     r_pr2=add_bd(bds,border,f"job:{jid}:profit_receipts","money",
     f"{jid} receipts ({rec['client']}, {tb_s})",
     fm(dec(jp_o["receipts"])),jp_o["receipts"],jp_rr,
     f"Total receipts: {fm(dec(jp_o['receipts']))}",window=p_win)
     r_pl=add_bd(bds,border,f"job:{jid}:profit_labour","money",
     f"{jid} labour ({rec['client']})",
     fm(dec(jp_o["labour"])),jp_o["labour"],jp_lr,
     f"Total labour: {fm(dec(jp_o['labour']))}",window=f"Job labour | As of {ref_at}")
     rp=add_bd(bds,border,f"job:{jid}:profit","money",
     f"{jid} {jp_o['label'].lower()} ({rec['client']}, {tb_s})",
     fm(dec(jp_o["profit"])),jp_o["profit"],jp_pr,
     f"{jp_o['label']}: {fm(dec(jp_o['profit']))} ({tb_s})",
     window=p_win,note=" ".join(jp_o["notes"]))
     rec["profit"]=jp_o
     rec["bIds"].update({"profit_income":f"job:{jid}:profit_income",
     "profit_receipts":f"job:{jid}:profit_receipts",
     "profit_labour":f"job:{jid}:profit_labour","profit":f"job:{jid}:profit"})
     rec["refs"].update({"profit_income":r_pi,"profit_receipts":r_pr2,
     "profit_labour":r_pl,"profit":rp})
 ht_bid,ht_ref="",0
 if held_time:
  ht_bid="time:held"
  ht_ref=add_bd(bds,border,ht_bid,"count","Held hours needing your check",
  str(len(held_time)),str(len(held_time)),htb,
  f"Total: {len(held_time)} held {'entry' if len(held_time)==1 else 'entries'}",
  window=f"Held hours as of {ref_at}")
 reopened_arch,roa_bid,roa_ref=_build_reopened_arch(
 t["jobs"],ijob,pbi_idx,money_unv,ref_at,tsfx,bds,border)
 jobs_month,jobs_month_map,money_snap=None,{},None
 if want_snap:
  all_pers=_collect_snap_periods(ms_rows,sm,rev_all,rec_all,ts_all,sel_per)
  for _j_s in split_det_j.values():
   for _sup,_sp in _j_s:
    if _sp and _sp not in all_pers:all_pers.append(_sp)
  jm_ids=list(dict.fromkeys(
  [j.get("job_id","")for j in t["jobs"]if j.get("job_id")]
  +[r["jid"]for r in rev_all if r["jid"]]
  +[r["jid"]for r in rec_all if r["jid"]]
  +list(split_det_j.keys())
  +[tr.get("job_id","")for tr in ts_all if tr.get("job_id")]))
  tb_lbl="ex GST" if gst_on else "no GST"
  for per in all_pers:
   jm_list,jm_bd_rows,jm_held=[],[],[]
   jm_rev,jm_rec,jm_lab,jm_prof=D(0),D(0),D(0),D(0)
   for jid in jm_ids:
    jmo,_ji,_jr,_jl,jmr=_job_profit_calc(
    jid,all_jm.get(jid,{}),rev_all,rec_all,unconf_j,
    ts_by_job.get(jid,[]),pmap,gst_on,per=per,has_rec=True,split_err=split_det_j,
    not_started=_is_held((jrec_map.get(jid)or{}).get("profit")),
    rmiss="receipts" in(jrec_map.get(jid)or{}).get("costMissing",[]))
    if not jmo:continue
    cl_n,st_n=jmeta(jid)
    pv=dec(jmo["profit"])
    if _is_held(jmo):
     jm_held.append({"id":jid,"label":f"{cl_n} - {st_n}",
     "detail":f"{HELD_LBL}: invoiced {fms(jmo['revenue'])}, no work or costs yet",
     "amount":jmo["revenue"]})
     continue
    jm_rev+=dec(jmo["revenue"]);jm_rec+=dec(jmo["receipts"])
    jm_lab+=dec(jmo["labour"]);jm_prof+=pv
    jbid=f"jobs:month:{per}:{jid}"
    jtb=jmo["taxBasis"]
    jref=add_bd(bds,border,jbid,"money",
    f"From your jobs: {jid} ({per_lbl(per)}, {jtb})",fm(pv),ms(pv),jmr,
    f"{jmo['label']}: {fm(pv)} ({jtb})",
    window=f"{per_lbl(per)} | Sheet jobs | As of {ref_at}",
    note=" ".join(jmo["notes"]))
    jm_list.append({"jobId":jid,"client":cl_n,"title":st_n,
    "revenue":jmo["revenue"],"revUnverified":bool(jmo.get("revUnverified")),
    "directCost":jmo["directCost"],"profit":jmo["profit"],
    "marginPct":jmo["marginPct"],"partial":jmo["partial"],"taxBasis":jtb,
    "gstEstimated":jmo.get("gstEstimated",False),
    "beforeOwnTime":jmo["beforeOwnTime"],"label":jmo["label"],
    "breakdownId":jbid,"ref":jref,"isCallout":is_co_jid(jid)})
   jm_list.sort(key=lambda x:(1 if x["marginPct"]is None else 0,
   x["marginPct"]if x["marginPct"]is not None else 999,dec(x["profit"]),x["jobId"]))
   for x in jm_list:
    inv_lbl="unverified" if x.get("revUnverified")else fms(x["revenue"])
    jm_bd_rows.append({"id":x["jobId"],"label":f"{x['client']} - {x['title']}",
    "detail":f"Invoiced {inv_lbl}, costs {fms(x['directCost'])}"
    +(f" | {RMISS_LBL}" if _is_rmiss(x)else ""),
    "amount":x["profit"]})
   ptbs={x["taxBasis"]for x in jm_list}
   ptb=(("mixed tax, partial" if len(ptbs)>1 else "tax unknown")
   if any(b in("tax unknown","mixed tax, partial")for b in ptbs)
   else("no GST" if ptbs=={"no GST"}else("mixed tax" if len(ptbs)>1 else tb_lbl)))
   jm_part=any(x["partial"]for x in jm_list)
   ptb_disp=f"{ptb}, partial" if(jm_part and "partial" not in ptb)else ptb
   jmb_id=f"jobs:month:{per}:profit"
   jm_nf=sum(1 for x in jm_list if _is_rmiss(x))
   jm_ht=sum((dec(x["amount"])for x in jm_held),D(0))
   jm_nt=" ".join(["Separate from whole-business gross profit."]
   +([f"Partial: {plur(jm_nf,'job')} with receipts missing (profit not final)."]if jm_nf else[])
   +([f"Not in this total: {fm(jm_ht)} deposits held on {plur(len(jm_held),'job')} not started."]
   if jm_held else[]))
   jmb_ref=add_bd(bds,border,jmb_id,"money",
   f"From your jobs ({per_lbl(per)}, {ptb_disp})",fm(jm_prof),ms(jm_prof),jm_bd_rows,
   f"From your jobs: {fm(jm_prof)}",
   window=f"{per_lbl(per)} ({ptb_disp}) | Sheet jobs | As of {ref_at}",
   note=jm_nt)
   jm_hx={}
   if jm_held:
    jhb=f"jobs:month:{per}:held"
    jhr=add_bd(bds,border,jhb,"money",f"Deposits held, jobs not started ({per_lbl(per)})",
    fm(jm_ht),ms(jm_ht),jm_held,f"Deposits held: {fm(jm_ht)} ({plur(len(jm_held),'job')})",
    window=f"{per_lbl(per)} | invoiced on jobs not started | As of {ref_at}",
    note="Not profit until work starts.")
    jm_hx={"held":{"count":len(jm_held),"total":ms(jm_ht),"breakdownId":jhb,"ref":jhr}}
   jobs_month_map[per]={"heading":"From your jobs","period":per,
   "periodLabel":per_lbl(per),"source":"Sheet jobs",
   "basis":"issued invoices & dated costs","taxBasis":ptb,
   "gstEstimated":False,
   "asOf":ref_at,"revenue":ms(jm_rev),"receipts":ms(jm_rec),"labour":ms(jm_lab),
   "profit":ms(jm_prof),"partial":jm_part,
   "beforeOwnTime":any(x["beforeOwnTime"]for x in jm_list),
   "breakdownId":jmb_id,"ref":jmb_ref,"jobs":jm_list,
   **jm_hx,
   **({"note":" ".join(([f"Partial: {plur(jm_nf,'job')} with receipts missing."]
   if jm_nf else[])+([f"Not in this total: {plur(len(jm_held),'job')} not started (deposits held: "
   "Other > Costs)."]if jm_held else[]))}if jm_nf or jm_held else{})}
  jobs_month=jobs_month_map.get(sel_per)
  money_snap=_build_money_snap(ms_rows,sm,t["connections"],vpays,t["invoices"],
  rec_all,ts_all,pmap,all_jm,all_pers,sel_per,ref_at,gst_on,tax_r,bds,border,abp,inv_by_rid)
 for ckey,_lnm,_cn,_sk in col_defs:
  for rec,_ms,_wt in byc_j.get(ckey,[]):
   ipd,od=rec["paid"],rec["overdueDays"]
   mchip,uchip=rec["moneyChip"],rec["unbilledChip"]
   mc_cls="mp" if ipd else("br" if od>0 else "mo")
   mc_h=(f"<span class='bg {mc_cls}'>{e(mchip)} "
   f"{rf(rec['refs']['moneyChip'])}</span>")if mchip else ""
   fh=(([f"<span class='bg bw'>{e(uchip)} {rf(rec['refs']['unbilledChip'])}</span>"]
   if uchip else[])
   +([f"<span class='bg br'>{od} days overdue "
   f"{rf(rec['refs']['overdue'])}</span>"]if od>0 else[])
   +[f"<span class='bg bw'>{e(cb)}</span>" for cb in rec.get("chaseBadges",[])]
   +(["<span class='bg br'>Blocked</span>"]if rec["blocked"]else[])
   +(["<span class='bg bw'>Stuck</span>"]
   if rec["stuck"]and not rec["blocked"]and not od else[])
   +(["<span class='bg bw'>Needs your eye</span>"]if rec["needsEye"]else[])
   +(["<span class='bg bw'>Draft invoice waiting</span>"]if rec["hasDraftInvoice"]else[])
   +[f"<span class='bg bw'>{e(x)}</span>" for x in rec["crDrafts"]])
   nds_h=f"<span class=nw>{e(rec['nextDueShort'])}</span>" if rec["nextDueShort"]else ""
   co_h=" <span class='bg co'>Call out</span>" if rec["isCallout"]else ""
   fparts=[
   f"<div class=f><span><b class=nw>{e(rec['id'])}</b>{co_h}</span>{mc_h}</div>",
   f"<div class='sm ln1'>{e(rec['client'])}</div>",
   f"<div class=ln1><b>{e(rec['shortTitle'])}</b></div>",
   ]
   if fh:fparts.append(f"<div class=fl>{''.join(fh)}</div>")
   fparts.append(f"<div class='f sm'><span class=ln1f>Next: {e(rec['nextStep'])}</span>"
   f"{nds_h}</div><div class='f sm'><span>{e(rec['progressShort'])} "
   f"{rf(rec['refs']['progress'])}</span></div>"
   f"<div class=bar><i style='width:{rec['pct']}%'></i></div>")
   if rec.get("time")and "hours" in rec["refs"]:
    tlc_h=(f"<span>{e(fms(rec['labourCost']))} {rf(rec['refs']['labour_cost'])}</span>"
    if rec["labourCost"]and "labour_cost" in rec["refs"]else "")
    fparts.append(f"<div class='f sm'><span>Time: {e(rec['time']['totalLabel'])} "
    f"{rf(rec['refs']['hours'])}</span>{tlc_h}</div>")
   if rec.get("profit")and "profit" in rec["refs"]:
    pr_o=rec["profit"]
    fparts.append(f"<div class='f sm'><span>{e(pr_o['label'])}: "
    f"<b>{e(fms(pr_o['profit']))}</b> {rf(rec['refs']['profit'])}</span></div>")
   if rec["homeAppUrl"]:
    fparts.append(f"<div class=hap><a href='{e(rec['homeAppUrl'])}' "
    f"target='_blank' rel='noopener noreferrer'>"
    f"{e(rec['homeAppLinkLabel'])}</a></div>")
   elif rec["homeAppText"]:
    fparts.append(f"<div class='hap m'>{e(rec['homeAppText'])}</div>")
   cls="c"+(" pd" if ipd else "")+(" ey" if rec["needsEye"]else "")
   byc.setdefault(ckey,[]).append(f"<div class='{cls}'>{''.join(fparts)}</div>")
 uchk=list(dict.fromkeys(chk))
 mstatus={
 "verified":not money_unv,"reason":unv_rsn,
 "bannerTitle":unv_t,"bannerDetail":unv_d,"bannerAction":unv_a,
 "lastGoodSummary":lg_sum,"holdReminders":money_unv,
 }
 # Deposits held on jobs not started (Other > Costs, out of Job profit) and
 # the count of jobs whose profit is not final because receipts are missing.
 dep_tr=[{"k":"d"+j["id"],"jobId":j["id"],"ti":f"{j['client']} - {j['shortTitle']}",
 "de":f"{j['column']}"+(f" | starts {j['start']}" if j.get("start")else ""),
 "am":fm(dec(j["profit"]["revenue"])),"mo":j["profit"]["revenue"],"bdId":j["bIds"]["profit"]}
 for j in jobs if _is_held(j.get("profit"))and j["bIds"].get("profit")]
 n_nf=sum(1 for j in jobs if _is_rmiss(j.get("profit")))
 pgroups=_wo_group(jobs,jextra,bds,border,ref_at)+[{"page":"Finance/Money","id":g[0],
 "heading":g[1],"rows":g[2]}for g in bill_g]+([{"page":"Finance/Money","id":"m:rem",
 "heading":f"Business reminders ({sum(1 for x in rems if not x['done'])} open)",
 "rows":_rem_rows(rems)}]if rems else[])+(
 [{"page":"Other/Costs","id":"c:dep","heading":f"Deposits held: jobs not started ({len(dep_tr)}), "
 "not profit yet","rows":dep_tr}]if dep_tr else[])+([{"page":"Other/Records","id":"r:pb",
 "heading":f"Price book changes ({len(pbc)})","rows":pbc}]if pbc else[])
 col_objs=[]
 for ckey,lnm,cn,sk in col_defs:
  col_objs.append({"key":cn,"name":cn,"stageKey":sk,"lane":lnm,
  "count":len(byc_j.get(ckey,[])),"breakdownId":col_bids[ckey],"ref":col_refs[ckey]})
 est_h=est_photo_h(len(col_defs),len(jobs),len(border))
 crop_h=PHOTO_CAP_H if est_h>PHOTO_CAP_H else 0
 data={
 "version":RENDERER_VERSION,"viewMode":"owner","ownerOnly":True,
 "business":biz,"asOf":as_of.isoformat(),"asOfLabel":fd(as_of),
 "refreshedAt":ref_at,"weekWindow":wk_range,"taxSuffix":tsfx,
 "exSuffix":ex_sfx,"sources":sources,"hasVisitsSchema":hvs,
 **({"visitClashes":vclashes,"doubleBookings":dbl,"dbLine":dbl_ln}if vclashes else{}),
 **({"visitWarnings":vwarns}if vwarns else{}),
 **({"visitNoCrew":vnocrew}if vnocrew else{}),
 "hasTimesheetsSchema":hts,
 "moneyStatus":mstatus,
 "headlines":headlines,"tiles":tile_objs,
 "week":[{"date":d.isoformat(),"label":fd(d),"text":s,"overdue":bool(o),
 **({"jobId":j}if j else{})}for d,s,o,j in wk],
 "weekBreakdownId":"week:items","weekRef":wref,
 **({"needsYouTime":held_time,"heldTimeBreakdownId":ht_bid,
 "heldTimeRef":ht_ref}if held_time else{}),
 **({"reopenedArchived":reopened_arch,"reopenedArchivedBreakdownId":roa_bid,
 "reopenedArchivedRef":roa_ref}if reopened_arch else{}),
 **({"jobsMonth":jobs_month,"jobsMonthByPeriod":jobs_month_map}
 if jobs_month else{}),
 **({"moneySnapshot":money_snap}if money_snap else{}),
 **({"groups":pgroups}if pgroups else{}),**({"reminders":_rem_page(rems)}if rems else{}),
 **({"jobProfitNote":f"partial: {plur(n_nf,'job')} with receipts missing"}if n_nf else{}),
 "columns":col_objs,"lanes":list(lanes.keys()),"jobs":jobs,
 **({"lostJobs":[{**x,"visits":vjob.get(x["id"],[])}for x in lost_jobs]}if lost_jobs else{}),
 "checks":uchk,
 "photoCropNote":crop_mark(crop_h),
 "breakdowns":bds,"breakdownOrder":border,
 }
 verify_breakdowns(data)
 txt_hdr=[f"{biz} | Board As of {ref_at} | v{RENDERER_VERSION}"]
 txt=[]
 if sources:txt.append("Sources: "+" | ".join(s["text"]for s in sources))
 if money_unv:
  txt.append(f"{unv_t}. {unv_d} {unv_a} {lg_sum}".strip())
 if headlines:
  txt.append("Headlines: "+" | ".join(
  f"{h['label']}: {h['value']} [{h['ref']}]"
  +(f" ({h['detail']}"+(f" [{h['detailRef']}]" if h.get("detailRef")else "")
  +(f"; {h['more']['text']} [{h['more']['ref']}]" if h.get("more")else "")+")"
  if h["detail"]else "")
  for h in headlines))
 if tile_objs:
  txt.append("Tiles: "+" | ".join(f"{tl['label']}: {tl['value']} [{tl['ref']}]"
  for tl in tile_objs))
 if reopened_arch:
  txt.append(f"Reopened archived jobs: {len(reopened_arch)} [{roa_ref}]")
  for ra in reopened_arch:
   txt.append(f"  - {ra['client']} - {ra['shortTitle']} ({ra['jobId']}): "
   f"{fms(ra['owing'])} owing [{ra['ref']}] ({ra['reason']}) | {ra['offer']} "
   "(stays archived until yes)")
 if held_time:
  txt.append(f"Needs you (held time): {len(held_time)} [{ht_ref}]")
  for ht in held_time:
   txt.append(f"  - {ht['title']} | {ht['detail']} | {ht['say']}")
 if money_snap:
  for p in money_snap["periods"]:
   hdr_p=f"{p['periodLabel']}, {p['taxBasis']}"
   if p.get("notReadYet"):
    txt.append(f"Money snapshot ({hdr_p}): {p['notReadMessage']} {p['footerNote']}")
   elif p["unavailable"]and not p["hasPrior"]:
    txt.append(f"Money snapshot ({hdr_p}): {p['unavailableMessage']} {p['footerNote']}")
   else:
    u_s=f"{p['unavailableMessage']} " if p["unavailable"]else ""
    sf_s=(f" | Shortfall: {fms(p['shortfall'])} [{p['refs']['shortfall']}]"
    if p["isLoss"]else "")
    rr_s=f" | {p['reportRef']}" if p["reportRef"]else ""
    st_s=" | unverified" if p["status"]=="unverified" else ""
    txt.append(f"Money snapshot ({hdr_p} | {p['sourceLabel']} | {p['basis']} basis"
    f"{rr_s} | As of {p['asOf']}{st_s}): {u_s}"
    f"Income {fms(p['income'])} [{p['refs']['income']}] | "
    f"Direct costs {fms(p['directCosts'])} [{p['refs']['directCosts']}] | "
    f"Business gross profit {fms(p['grossProfit'])} [{p['refs']['grossProfit']}] | "
    f"Overheads {fms(p['overheads'])} [{p['refs']['overheads']}] | "
    f"Left {fms(p['left'])} [{p['refs']['left']}]{sf_s} | {p['footerNote']}")
    for ol in p["overheadLines"]:
     oref=f" [{ol['refNum']}]" if ol.get("refNum")else ""
     txt.append(f"  - Overhead: {ol['ref']}: {fms(ol['amount'])}{oref}")
 if jobs_month_map:
  for per_k in sorted(jobs_month_map):
   jm_i=jobs_month_map[per_k]
   if per_k!=sel_per and not jm_i["jobs"]:continue
   pt_j=", partial" if jm_i.get("partial")and not jm_i["taxBasis"].endswith("partial")else ""
   txt.append(f"From your jobs ({jm_i['periodLabel']}, {jm_i['taxBasis']}{pt_j} | "
   f"{jm_i['source']} | {jm_i['basis']} | As of {jm_i['asOf']}): "
   f"{fms(jm_i['profit'])} [{jm_i['ref']}]")
   if jm_i.get("note"):txt.append(f"  {jm_i['note']}")
   if jm_i.get("held"):
    hx=jm_i["held"]
    txt.append(f"  Deposits held, jobs not started (not in this total): {fms(hx['total'])} "
    f"[{hx['ref']}] ({plur(hx['count'],'job')})")
   for x in jm_i["jobs"]:
    iv_s="unverified" if x.get("revUnverified")else fms(x["revenue"])
    txt.append(f"  - {x['client']} - {x['title']}: {fms(x['profit'])} [{x['ref']}] "
    f"(invoiced {iv_s}, costs {fms(x['directCost'])})"
    +(f" | {RMISS_LBL}" if _is_rmiss(x)else ""))
 for g in pgroups:
  gt=sum((dec(r.get("mo"))or D(0)for r in g["rows"]),D(0))
  gr=(bds.get(GROUP_BD.get(g["id"],""))or{}).get("ref")
  txt.append(f"{g['heading']}"+(f": {fm(gt)}" if any("mo"in r for r in g["rows"])else "")
  +(f" [{gr}]" if gr else ""))
  for r in g["rows"]:
   rr=(bds.get(r.get("bdId")or "")or{}).get("ref")
   txt.append(f"  - {r['ti']}"+(f": {r['am']}" if r.get("am")else "")+(f" [{rr}]" if rr else "")
   +(f" | {r['de']}" if r.get("de")else "")+(f" | {r['bad']}" if r.get("bad")else ""))
 for v in dbl+vclashes+vnocrew+vwarns:txt.append(v["summary"])
 txt.append(f"This week ({wk_range}): {len(wk)} [{wref}]")
 d_txt=lambda d:_dl(d)if is_rm(d)or is_cd(d)else f"{d.get('draft_id')} ({d.get('ref')})"
 if ready_d:
  txt.append("Ready for your yes: "+"; ".join(d_txt(d)for d in ready_d))
 if blocked_d:
  txt.append("Blocked drafts: "+"; ".join(
  f"{d_txt(d)}: {act_s}" for d,act_s in blocked_d))
 txt.append("Columns (left to right): "+" | ".join(
 f"{cn} ({len(byc_j.get(ckey,[]))}) [{col_refs[ckey]}]"
 for ckey,_lnm,cn,_sk in col_defs))
 for ckey,_lnm,cn,_sk in col_defs:
  citems=byc_j.get(ckey,[])
  txt.append(f"\n=== {cn} ({len(citems)}) [{col_refs[ckey]}] ===")
  if not citems:txt.append("  (none)");continue
  for rec,_ms,_wt in citems:
   due_p=f" ({rec['nextDue']})" if rec["nextDue"]else ""
   row=[rec["id"]]+(["[Call out]"]if rec["isCallout"]else[])+[rec["client"],rec["shortTitle"]]
   if rec["moneyChip"]:row.append(f"{rec['moneyChip']} [{rec['refs']['moneyChip']}]")
   if rec["unbilledChip"]:row.append(f"{rec['unbilledChip']} [{rec['refs']['unbilledChip']}]")
   if rec["faceFlags"]:
    fls=[f"{f} [{rec['refs']['overdue']}]" if "days overdue" in f else f
    for f in rec["faceFlags"]]
    row.append("["+", ".join(fls)+"]")
   row.append(f"Next: {rec['nextStep']}{due_p}")
   row.append(f"{rec['progressShort']} [{rec['refs']['progress']}]")
   if rec.get("time")and "hours" in rec["refs"]:
    th_s=f"Time: {rec['time']['totalLabel']} [{rec['refs']['hours']}]"
    if rec["labourCost"]and "labour_cost" in rec["refs"]:
     th_s+=f" ({fms(rec['labourCost'])} [{rec['refs']['labour_cost']}])"
    row.append(th_s)
   if rec.get("profit")and "profit" in rec["refs"]:
    row.append(f"{rec['profit']['label']}: {fms(rec['profit']['profit'])} "
    f"[{rec['refs']['profit']}]")
   if rec["homeAppUrl"]:
    row.append(f"{rec['homeAppLinkLabel']}: {rec['homeAppUrl']}")
   elif rec["homeAppText"]:
    row.append(rec["homeAppText"])
   txt.append(" | ".join(row))
 txt.append("\n=== Numbered breakdowns ===")
 bd_h=_fmt_bds(border,bds,txt)
 det_h=[]
 txt.append("\n=== Job details ===")
 for ckey,_lnm,_cn,_sk in col_defs:
  for rec,money_s,wt in byc_j.get(ckey,[]):
   due_p=f" ({rec['nextDue']})" if rec["nextDue"]else ""
   txt.append(f"Full details: {rec['id']} - {rec['title']}")
   mrefs=f"[{rec['refs']['invoiced']}/{rec['refs']['paid']}/{rec['refs']['owing']}]"
   msfx=rec["moneyTaxSuffix"]or(f" ({rec['moneyHeadingTax']})" if rec["moneyHeadingTax"]else "")
   co_t=" [Call out]" if rec["isCallout"]else ""
   txt.append(f"{rec['id']}{co_t} | {rec['column']} | {rec['progress']} | "
   f"{rec['title']} ({rec['client']}) | Next: {rec['nextStep']}{due_p} | "
   f"Waits: {wt} | {money_s}{msfx} {mrefs}")
   txt.append(f"  Progress ref: [{rec['refs']['progress']}]")
   ct_extra=(f"Contact: {rec['clientContact']}" if(rec["clientContact"]
   and rec["clientContact"].lower()!=rec["client"].lower())else "")
   c_det=" | ".join(x for x in(rec["client"],ct_extra,
   f"Phone: {rec['clientPhone']}" if rec["clientPhone"]else "",
   f"Email: {rec['clientEmail']}" if rec["clientEmail"]else "")if x)
   txt.append(f"  Client: {c_det}")
   if rec["siteAddress"]:txt.append(f"  Site: {rec['siteAddress']}")
   if rec["jobFilesUrl"]:txt.append(f"  Job files: {rec['jobFilesUrl']}")
   if hvs and rec.get("visits"):
    vs_t="; ".join(f"{v['purpose']} {v['start']}"+(f" to {v['end']}" if v["end"]else "")
    +(f" - {v['crew'] or 'no crew yet'}" if "crew" in v else "")
    +(f", van {v['van']}" if v.get("van")else "")
    +(f" [Booked {v['offDay']}]" if v.get("offDay")else "")+(f" [{v['xn']}]" if v.get("xn")else "")
    +(f" [CLASH: {v['clashWith']}]" if v.get("clash")else "")for v in rec["visits"])
    txt.append(f"  Visits: {vs_t}")
   if rec.get("afterHours"):txt.append(f"  {rec['afterHours']}")
   if rec["start"]or rec["finish"]or rec["finishedOn"]:
    ds=" | ".join(x for x in(
    f"Start {rec['start']}" if rec["start"]else "",
    f"Planned finish {rec['finish']}" if rec["finish"]else "",
    f"Finished {rec['finishedOn']}" if rec["finishedOn"]else "")if x)
    txt.append(f"  Dates: {ds}")
   if rec["claimSchedule"]:txt.append(f"  Claim schedule: {rec['claimSchedule']}")
   if rec["stillToBill"]and "still_to_bill" in rec["refs"]:
    txt.append(f"  Still to bill: {fms(rec['stillToBill'])}{tsfx} "
    f"[{rec['refs']['still_to_bill']}]")
   eye_ex,prog_ex=rec["eyeExtra"],rec["progressNoteExtra"]
   txt.append(f"  Status: {rec['whyHere']}")
   if eye_ex:txt.append(f"  Needs your eye: {'; '.join(eye_ex)}")
   if rec.get("stuckReasons"):
    sd_ref=f" [{rec['refs']['stage_days']}]" if "stage_days" in rec["refs"]else ""
    txt.append(f"  Stuck: {'; '.join(rec['stuckReasons'])}{sd_ref}")
   if prog_ex:txt.append(f"  Progress note: {prog_ex}")
   if rec["faceFlags"]:txt.append(f"  Flags: {', '.join(rec['faceFlags'])}")
   unag=[]
   for qx in rec["quotes"]:
    txt.append(f"  {fmt_qhdr(qx)}")
    if qx.get("linesMissing"):txt.append("    - Line items still missing")
    else:
     for ln in qx["lines"]:
      if ln.get("isVariation")and not ln.get("varAgreed"):
       unag.append(ln)
      else:
       txt.append(f"    - {fmt_qline(ln,ex_sfx)}")
   if unag:
    txt.append("  Unagreed extras: "+"; ".join(fmt_qline(ln,ex_sfx)for ln in unag))
   if rec["invoices"]:
    txt.append("  Invoices: "+"; ".join(fmt_inv(x)for x in rec["invoices"]))
```
