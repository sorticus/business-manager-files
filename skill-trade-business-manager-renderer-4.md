**Skill split instructions.** Load only for a first-use write or rewrite of the board, with all five renderer skills (`trade-business-manager-renderer-1` to `-renderer-5`, in order), by the steps at the top of part 1. This is part 4 of 5: write every line of its fenced `python` block, each line followed by exactly one newline character, to `part-4.py`. It must be 93,087 bytes, SHA-256 `d9b638f067d00c6b1c6cb3c86fc430d1299e0ddc7133addff64a35f8e73dd083`.

```python
   if rec["payments"]:
    txt.append("  Payments: "+"; ".join(
    f"{px['id']} {fms(px['amount'])} on {px['invoiceId']}"
    +(f" ({px['receivedOn']})" if px["receivedOn"]else "")for px in rec["payments"]))
   txt+=[f"  {l}: {a}{x} [{r}]"for l,a,x,r in _cost_ln(rec,tsfx)]
   if(not rec["actualCost"])and rec["costPartial"]:
    txt.append(f"  Recorded so far (missing: {', '.join(rec['costMissing'])})")
   if rec.get("time")and "hours" in rec["refs"]:
    ti_r=rec["time"]
    ps_t=", ".join(f"{tp['label']} {tp['hoursLabel']}" for tp in ti_r["people"])
    tl_t=(f" | Labour cost {fms(rec['labourCost'])} [{rec['refs']['labour_cost']}]"
    if rec["labourCost"]and "labour_cost" in rec["refs"]else "")
    txt.append(f"  Time: {ti_r['totalLabel']} [{rec['refs']['hours']}] ({ps_t}){tl_t}")
    for dy in ti_r["days"]:
     ds_t=", ".join(f"{tp['label']} {cv}" for tp,cv in zip(ti_r["people"],dy["cells"])
     if cv!="-")
     txt.append(f"    - {dy['label']}: {ds_t}")
    for tn in ti_r["notes"]:
     txt.append(f"    Note: {tn}")
   if rec.get("heldTime"):
    for ht in rec["heldTime"]:
     txt.append(f"  Needs you (held time): {ht['title']} - {ht['detail']} ({ht['say']})")
   if rec.get("profit")and "profit" in rec["refs"]:
    pr_o=rec["profit"]
    mp_s=f" ({pr_o['marginPct']}%)" if pr_o["marginPct"]is not None else ""
    txt.append(f"  {pr_o['heading']}: {fms(pr_o['profit'])}{mp_s} "
    f"[{rec['refs']['profit']}] (Job income {fms(pr_o['revenue'])} "
    f"[{rec['refs']['profit_income']}], Receipts {fms(pr_o['receipts'])} "
    f"[{rec['refs']['profit_receipts']}], Labour {fms(pr_o['labour'])} "
    f"[{rec['refs']['profit_labour']}])")
    for pn in pr_o["notes"]:txt.append(f"    Note: {pn}")
   if rec["notes"]:txt.append(f"  Notes: {rec['notes']}")
   if rec.get("crewNote"):txt.append(f"  Crew note (owner-only): {rec['crewNote']}")
   if rec["homeAppUrl"]:
    ht_s=f" ({rec['homeAppText']})" if rec["homeAppText"]else ""
    txt.append(f"  {rec['homeAppLinkLabel']}: {rec['homeAppUrl']}{ht_s}")
   elif rec["homeAppText"]:
    txt.append(f"  {rec['homeAppText']}")
   c_parts=[e(rec["client"])]
   if rec["clientContact"]and rec["clientContact"].lower()!=rec["client"].lower():
    c_parts.append(f"Contact: {e(rec['clientContact'])}")
   if rec["clientPhone"]:
    tel_u="tel:"+re.sub(r"[^+\d]","",rec["clientPhone"])
    c_parts.append(f"<a href='{e(tel_u)}'>{e(rec['clientPhone'])}</a>")
   if rec["clientEmail"]:
    c_parts.append(f"<a href='mailto:{e(rec['clientEmail'])}'>{e(rec['clientEmail'])}</a>")
   dates_s=" | ".join(x for x in(
   f"Start {rec['start']}" if rec["start"]else "",
   f"Planned finish {rec['finish']}" if rec["finish"]else "",
   f"Finished {rec['finishedOn']}" if rec["finishedOn"]else "")if x)
   co_dh=" <span class='bg co'>Call out</span>" if rec["isCallout"]else ""
   dp=[
   "<div class=fdh>Full details</div>",
   f"<div class=f><b>{e(rec['id'])} - {e(rec['title'])}{co_dh}</b>"
   f"<span class=m>{e(rec['column'])}</span></div>",
   f"<div class=sm>{' | '.join(c_parts)}</div>",
   ]
   if rec["siteAddress"]:
    mu="https://maps.google.com/?q="+uquote(rec["siteAddress"])
    dp.append(f"<div class=sm>Site: <a href='{e(mu)}'>{e(rec['siteAddress'])}</a></div>")
   if rec["jobFilesUrl"]:
    dp.append(f"<div class=sm><a href='{e(rec['jobFilesUrl'])}'>Job files</a></div>")
   if hvs and rec.get("visits"):
    vh="".join(
    f"<div class='{'sm od' if(v.get('clash')or v.get('offDay'))else 'sm'}'>"
    f"{e(v['purpose'])}: {e(v['start'])}"
    +(f" to {e(v['end'])}" if v["end"]else "")
    +(f" - Booked {e(v['offDay'])}" if v.get("offDay")else "")
    +(f" - {e(v['xn'])}" if v.get("xn")else "")
    +(f" - Visit clash ({e(v.get('clashWith',''))})" if v.get("clash")else "")+"</div>"
    for v in rec["visits"])
    dp.append(f"<div class=blk><b>Visits</b>{vh}</div>")
   if dates_s:dp.append(f"<div class=sm>{e(dates_s)}</div>")
   dp.append(f"<div class=sm>Progress: {e(rec['progress'])} ({rec['pct']}%) "
   f"{rf(rec['refs']['progress'])}</div>"
   f"<div class=why>{e(rec['whyHere'])}</div>")
   if eye_ex:
    dp.append(f"<div class='sm od'>Needs your eye: {e('; '.join(eye_ex))}</div>")
   if rec.get("stuckReasons"):
    sd_h=f" {rf(rec['refs']['stage_days'])}" if "stage_days" in rec["refs"]else ""
    dp.append(f"<div class='sm od'>Stuck: {e('; '.join(rec['stuckReasons']))}{sd_h}</div>")
   if prog_ex:
    dp.append(f"<div class=sm>{e(prog_ex)}</div>")
   nd_h=f" ({e(rec['nextDue'])})" if rec["nextDue"]else ""
   dp.append(f"<div>Next: {e(rec['nextStep'])}{nd_h}</div>")
   if rec["waits"]:dp.append(f"<div class=sm>Waiting: {e(wt)}</div>")
   if rec["quotes"]:
    qh=[]
    for qx in rec["quotes"]:
     qh.append(f"<div><b>{e(fmt_qhdr(qx))}</b></div>")
     if qx.get("linesMissing"):
      qh.append("<div class='sm m'>- Line items still missing</div>")
     else:
      for ln in qx["lines"]:
       if not(ln.get("isVariation")and not ln.get("varAgreed")):
        qh.append(f"<div class=sm>- {e(fmt_qline(ln,ex_sfx))}</div>")
    dp.append(f"<div class=blk>{''.join(qh)}</div>")
   if unag:
    uh="".join(f"<div class=sm>- {e(fmt_qline(ln,ex_sfx))}</div>" for ln in unag)
    dp.append(f"<div class=blk><b>Unagreed extras</b>{uh}</div>")
   if rec["invoices"]:
    ih="".join(f"<div class=sm>{e(fmt_inv(x))}</div>" for x in rec["invoices"])
    dp.append(f"<div class=blk>{ih}</div>")
   if rec["payments"]:
    ph=[]
    for px in rec["payments"]:
     rd_h=f" ({e(px['receivedOn'])})" if px["receivedOn"]else ""
     ph.append(f"<div class=sm>Pay {e(px['id'])}: {e(fms(px['amount']))} on "
     f"{e(px['invoiceId'])}{rd_h}</div>")
    dp.append(f"<div class=blk>{''.join(ph)}</div>")
   cr_h=(f" | Credits: -{e(fms(rec['money']['credited']))} {rf(rec['refs']['credits'])}"
   if rec["money"].get("credited")and "credits" in rec["refs"]else "")
   msfx_h=rec["moneyTaxSuffix"]or(f" ({rec['moneyHeadingTax']})" if rec["moneyHeadingTax"]else "")
   dp.append(f"<div class='blk m'>Sent invoiced: {e(fms(rec['money']['invoiced']))} "
   f"{rf(rec['refs']['invoiced'])} | Received: {e(fms(rec['money']['paid']))} "
   f"{rf(rec['refs']['paid'])}{cr_h} | Sent owing: {e(fms(rec['money']['owing']))} "
   f"{rf(rec['refs']['owing'])}{e(msfx_h)}</div>")
   if rec["claimSchedule"]:
    dp.append(f"<div class=sm>Claim schedule: {e(rec['claimSchedule'])}</div>")
   if rec["stillToBill"]and "still_to_bill" in rec["refs"]:
    dp.append(f"<div class=sm>Still to bill: {e(fms(rec['stillToBill']))}{e(tsfx)} "
    f"{rf(rec['refs']['still_to_bill'])}</div>")
   dp+=[f"<div class=sm>{e(l)}: {e(a)}{e(x)} {rf(r)}</div>"for l,a,x,r in _cost_ln(rec,tsfx)]
   if(not rec["actualCost"])and rec["costPartial"]:
    dp.append(f"<div class='sm m'>Recorded so far (missing: "
    f"{e(', '.join(rec['costMissing']))})</div>")
   ti_r,jht=rec.get("time"),rec.get("heldTime")
   has_t=bool(ti_r and "hours" in rec["refs"])
   pr_h=""
   if rec.get("profit")and "profit" in rec["refs"]:
    pr_o=rec["profit"]
    mp_s=f" ({pr_o['marginPct']}%)" if pr_o["marginPct"]is not None else ""
    pns="".join(f"<div class='sm m'>{e(n)}</div>" for n in pr_o["notes"])
    pr_h=(f"<div class=blk data-slot='job-profit'><b>{e(pr_o['heading'])}</b>: "
    f"<b>{e(fms(pr_o['profit']))}</b>{e(mp_s)} {rf(rec['refs']['profit'])} "
    f"<span class=sm>(Job income {e(fms(pr_o['revenue']))} "
    f"{rf(rec['refs']['profit_income'])}, Receipts {e(fms(pr_o['receipts']))} "
    f"{rf(rec['refs']['profit_receipts'])}, Labour {e(fms(pr_o['labour']))} "
    f"{rf(rec['refs']['profit_labour'])})</span>{pns}</div>")
   else:
    pr_h="<div data-slot='job-profit'></div>"
   if has_t or jht:
    tb=[]
    if has_t:
     ps=" | ".join(f"{e(p['label'])} <b>{e(p['hoursLabel'])}</b>" for p in ti_r["people"])
     tl=(
     f" | Labour cost <b>{e(fms(rec['labourCost']))}</b> {rf(rec['refs']['labour_cost'])}"
     if rec["labourCost"]and "labour_cost" in rec["refs"]else "")
     dh="".join(f"<div class=sm>- {e(dy['label'])}: "+", ".join(
     f"{e(p['label'])} {e(c)}" for p,c in zip(ti_r["people"],dy["cells"])if c!="-")
     +"</div>" for dy in ti_r["days"])
     tn="".join(f"<div class='sm m'>{e(n)}</div>" for n in ti_r["notes"])
     tb.append(f"<b>Time</b>: {e(ti_r['totalLabel'])} {rf(rec['refs']['hours'])} "
     f"({ps}){tl}{dh}{tn}")
    if jht:
     tb.append("".join(f"<div class=sm><b>Needs you</b>: {e(h['title'])} - {e(h['detail'])}"
     f" <span class=m>({e(h['say'])})</span></div>" for h in jht))
    dp.append(f"<div class=blk data-slot='job-hours-labour'>{''.join(tb)}</div>{pr_h}")
   else:
    dp.append(f"<div data-slot='job-hours-labour'></div>{pr_h}")
   if rec["notes"]:dp.append(f"<div class='blk sm'>Notes: {e(rec['notes'])}</div>")
   if rec.get("crewNote"):
    dp.append(f"<div class='blk sm'>Crew note (owner-only): {e(rec['crewNote'])}</div>")
   if rec["homeAppUrl"]:
    ht_h=(f" <span class='sm m'>({e(rec['homeAppText'])})</span>"
    if rec["homeAppText"]else "")
    dp.append(f"<div class=hap><a href='{e(rec['homeAppUrl'])}' "
    f"target='_blank' rel='noopener noreferrer'>"
    f"{e(rec['homeAppLinkLabel'])}</a>{ht_h}</div>")
   elif rec["homeAppText"]:
    dp.append(f"<div class='hap m'>{e(rec['homeAppText'])}</div>")
   det_h.append(f"<div class=jd>{''.join(dp)}</div>")
 hl_parts=[]
 for h in headlines:
  dref=rf(h["detailRef"])if h.get("detailRef")else ""
  mx=h.get("more")
  dh=(f" <span class=m>({e(h['detail'])}{' '+dref if dref else ''}"
  +(f"; {e(mx['text'])} {rf(mx['ref'])}" if mx else "")+")</span>")if h["detail"]else ""
  hl_parts.append(f"<div class=hb><b>{e(h['value'])}</b> {rf(h['ref'])} "
  f"{e(h['label'])}{dh}</div>")
 ch="".join(f"<div class=col><div class=f><b>{e(cn)}</b>"
 f"<span>{len(byc.get(ckey,[]))} {rf(col_refs[ckey])}</span></div>"
 f"{''.join(byc.get(ckey,[]))or '<div class=sm>-</div>'}</div>"
 for ckey,_lnm,cn,_sk in col_defs)
 th="".join(f"<div class='t{' on' if tl['value']else ''}'><b>{tl['value']}</b> "
 f"{rf(tl['ref'])} {e(tl['label'])}</div>" for tl in tile_objs)
 wh="".join(f"<div class='sm{' od' if o else ''}'><b>{e(fd(d))}</b> {e(s)}"
 +(" <span class='bg co'>Call out</span>" if is_co_jid(j)else "")+"</div>"
 for d,s,o,j in wk)or "<div class=sm>None</div>"
 srch=("<div class=srcs>"+"".join(
 f"<span class='bg {'mp' if s['ok']else 'bw'}'>{e(s['text'])}</span>"
 for s in sources)+"</div>")if sources else ""
 lost_h=[]
 if lost_jobs:
  txt.extend(["",f"=== Lost and cancelled ({len(lost_jobs)}): in no column; "
  "their money stays in the money totals ==="])
  for x in lost_jobs:
   ln=(f"{x['id']} | {x['client']} | {x['shortTitle']} | lost {x['lostOn']} (was in "
   f"{x['column']}) | {x['reason']} | Money: {x['moneyLine']}"
   +(" [Call out]" if x.get("isCallout")else ""))
   docs="; ".join([f"Quote {q['id']} v{q['version']} {q['status']} {fms(q['total'])}"
   for q in x["quotes"]]+[f"{i['id']} ({'credit on '+i['creditFor']if i['isCredit']else i['kind']}"
   f", {i['status']}) {'-' if i['isCredit']else ''}{fms(i['total'])}" for i in x["invoices"]]
   +[f"Pay {p['id']} {fms(p['amount'])} on {p['invoiceId']} ({p['receivedOn']})"
   for p in x["payments"]])
   txt.append("- "+ln+(f"\n  {docs}" if docs else ""))
   co_lh=" <span class='bg co'>Call out</span>" if x.get("isCallout")else ""
   lost_h.append(f"<div class=sm><b>{e(x['id'])}</b>{co_lh} {e(x['client'])} - "
   f"{e(x['shortTitle'])}: lost {e(x['lostOn'])} (was in {e(x['column'])}). {e(x['reason'])}. "
   f"<span class=m>Money: {e(x['moneyLine'])}{'; '+e(docs) if docs else ''}</span></div>")
 losth=(f"<div class=s data-lost-jobs='1'><b>Lost and cancelled ({len(lost_jobs)})</b>"
 f"{''.join(lost_h)}</div>")if lost_h else ""
 if uchk:txt.extend(["","Check these:"]+[f"- {c}" for c in uchk])
 chkh=(f"<div class=chk><b>Check these</b><ul>{''.join(f'<li>{e(c)}</li>' for c in uchk)}"
 "</ul></div>")if uchk else ""
 bdsh=(f"<div class=bds><b>Numbered breakdowns</b>"
 f"<div class=dg>{''.join(bd_h)}</div></div>")if bd_h else ""
 deth=(f"<div class=det><b>Job details</b><div class=dg>{''.join(det_h)}"
 "</div></div>")if det_h else ""
 unvh=(f"<div class=unv><b>{e(unv_t)}</b><div>{e(unv_d)}</div>"
 f"<div>{e(unv_a)}</div><div class=sm>{e(lg_sum)}</div></div>")if money_unv else ""
 ovh=("<div class=ov>Phone backup (overview image only) - open the Board Page to tap "
 "numbers or expand cards.</div>")
 hl_sec=f"<div class=hl>{''.join(hl_parts)}</div>" if hl_parts else ""
 st_sec=f"<div class=s><b>Stuck</b><div class=ts>{th}</div></div>" if th else ""
 ro_sec=(
 f"<div class=s data-reopened-archived='1'><b>Reopened archived jobs "
 f"({len(reopened_arch)} {rf(roa_ref)})</b><div class=wk>"+"".join(
 f"<div class=sm><b>{e(ra['client'])} - {e(ra['shortTitle'])}</b>"
 +(" <span class='bg co'>Call out</span>" if ra.get("isCallout")else "")
 +f" ({e(ra['jobId'])}) - <b>{e(fms(ra['owing']))} owing</b> {rf(ra['ref'])} "
 f"({e(ra['reason'])}) - <span class=m>{e(ra['offer'])} "
 f"(stays archived until yes)</span></div>" for ra in reopened_arch)
 +"</div></div>"
 )if reopened_arch else ""
 ny_sec=(
 f"<div class=s data-needs-you-time='1'><b>Needs you ({len(held_time)} {rf(ht_ref)})</b>"
 f"<div class=wk>"+"".join(
 f"<div class=sm><b>{e(ht['title'])}</b> - {e(ht['detail'])} "
 f"<span class=m>({e(ht['say'])})</span></div>" for ht in held_time)
 +"</div></div>"
 )if held_time else ""
 ms_sec=""
 if money_snap:
  msp=[]
  for p in money_snap["periods"]:
   hdr_p=f"{p['periodLabel']} ({p['taxBasis']})"
   if p.get("notReadYet"):
    msp.append(f"<div class=sm><b>{e(hdr_p)}</b>: {e(p['notReadMessage'])} "
    f"<span class=m>{e(p['footerNote'])}</span></div>")
   elif p["unavailable"]and not p["hasPrior"]:
    msp.append(f"<div class=sm><b>{e(hdr_p)}</b>: {e(p['unavailableMessage'])} "
    f"<span class=m>{e(p['footerNote'])}</span></div>")
   else:
    u_h=f"<div class='sm od'>{e(p['unavailableMessage'])}</div>" if p["unavailable"]else ""
    sf_h=(f" | <span class=od>Shortfall <b>{e(fms(p['shortfall']))}</b> "
    f"{rf(p['refs']['shortfall'])}</span>")if p["isLoss"]else ""
    rr_h=f" | {e(p['reportRef'])}" if p["reportRef"]else ""
    st_h=" | unverified" if p["status"]=="unverified" else ""
    oh_rows="".join(
    f"<div class='sm m'>- {e(ol['ref'])}: {e(fms(ol['amount']))}"
    f"{' '+rf(ol['refNum'])if ol.get('refNum')else ''}</div>"
    for ol in p["overheadLines"])
    msp.append(
    f"<div class=blk><b>{e(hdr_p)}</b> "
    f"<span class=m>({e(p['sourceLabel'])} | {e(p['basis'])} basis{rr_h} | "
    f"As of {e(p['asOf'])}{st_h})</span>{u_h}"
    f"<div class=sm>Income <b>{e(fms(p['income']))}</b> {rf(p['refs']['income'])} | "
    f"Direct costs <b>{e(fms(p['directCosts']))}</b> {rf(p['refs']['directCosts'])}</div>"
    f"<div class=sm>Business gross profit <b>{e(fms(p['grossProfit']))}</b> "
    f"{rf(p['refs']['grossProfit'])} | Overheads <b>{e(fms(p['overheads']))}</b> "
    f"{rf(p['refs']['overheads'])} | Left <b>{e(fms(p['left']))}</b> "
    f"{rf(p['refs']['left'])}{sf_h}</div>{oh_rows}"
    f"<div class='sm m'>{e(p['footerNote'])}</div></div>")
  ms_sec=f"<div class=s data-money-snapshot='1'><b>Money snapshot</b>{''.join(msp)}</div>"
 jm_sec=""
 if jobs_month_map:
  jmp=[]
  for per_k in sorted(jobs_month_map):
   jm_i=jobs_month_map[per_k]
   if per_k!=sel_per and not jm_i["jobs"]:continue
   jmr_h="".join(
   f"<div class=sm>- {e(x['client'])} - {e(x['title'])}"
   +(" <span class='bg co'>Call out</span>" if x.get("isCallout")else "")
   +f": <b>{e(fms(x['profit']))}</b> "
   f"{rf(x['ref'])} <span class=m>(Invoiced "
   f"{'unverified' if x.get('revUnverified')else e(fms(x['revenue']))}, "
   f"costs {e(fms(x['directCost']))}){' | '+RMISS_LBL if _is_rmiss(x)else ''}"
   "</span></div>" for x in jm_i["jobs"])
   hx=jm_i.get("held")
   if hx:jmr_h=(f"<div class=sm>Deposits held, jobs not started (not in this total): "
   f"<b>{e(fms(hx['total']))}</b> {rf(hx['ref'])} ({plur(hx['count'],'job')})</div>")+jmr_h
   if jm_i.get("note"):jmr_h=f"<div class='sm m'>{e(jm_i['note'])}</div>"+jmr_h
   pt_h=", partial" if jm_i.get("partial")and not jm_i["taxBasis"].endswith("partial")else ""
   jmp.append(
   f"<div class=blk><b>From your jobs ({e(jm_i['periodLabel'])}, "
   f"{e(jm_i['taxBasis'])}{pt_h})</b> "
   f"<b>{e(fms(jm_i['profit']))}</b> {rf(jm_i['ref'])} "
   f"<div class='sm m'>{e(jm_i['source'])} | {e(jm_i['basis'])} | "
   f"As of {e(jm_i['asOf'])}</div>{jmr_h}</div>")
  jm_sec=f"<div class=s data-jobs-month='1'>{''.join(jmp)}</div>"
 for g in pgroups:
  gr=(bds.get(GROUP_BD.get(g["id"],""))or{}).get("ref")
  gt=sum((dec(r.get("mo"))or D(0)for r in g["rows"]),D(0))
  gm=f" <b>{e(fm(gt))}</b>" if any("mo"in r for r in g["rows"])else ""
  jm_sec+=(f"<div class=s data-group='{e(g['id'])}'><b>{e(g['heading'])}</b>{gm}"
  +(f" {rf(gr)}" if gr else "")+"".join(
  f"<div class=sm>- {e(r['ti'])}"+(f": <b>{e(r['am'])}</b>" if r.get("am")else "")
  +(f" {rf(bds[r['bdId']]['ref'])}" if r.get("bdId")in bds else "")
  +(f" <span class=m>({e(r['de'])})</span>" if r.get("de")else "")
  +(f" <span class='bg br'>{e(r['bad'])}</span>" if r.get("bad")else "")+"</div>"
  for r in g["rows"])+"</div>")
 out_dir.mkdir(parents=True,exist_ok=True)
 tag=as_of.isoformat()
 hp,tp=out_dir/f"board-{tag}.html",out_dir/f"board-{tag}.txt"
 jp,cp=out_dir/f"board-{tag}.json",out_dir/f"board-{tag}.canvas.tsx"
 vch=("".join(f"<div class=unv>{e(vc['summary'])}</div>" for vc in dbl+vclashes)
 +"".join(f"<div class=chk>{e(vw['summary'])}</div>" for vw in vnocrew+vwarns))
 def write_files(cnote):
  data["photoCropNote"]=cnote
  crph=f"<div class=chk><b>Photo cut off:</b> {e(cnote)}</div>" if cnote else ""
  page=(f"<!DOCTYPE html><meta charset=utf-8>"
  f"<meta name=viewport content='width=device-width,initial-scale=1'>"
  f"<title>{e(biz)}</title><style>{CSS}</style>"
  f"<header><b>{e(biz)}</b><span>As of {e(ref_at)}</span></header>{srch}{ovh}{crph}{unvh}{vch}"
  f"{hl_sec}{ms_sec}{jm_sec}{ro_sec}{st_sec}{ny_sec}"
  f"<div class=s><b>This week ({e(wk_range)} - {len(wk)} {rf(wref)})</b>"
  f"<div class=wk>{wh}</div></div>"
  f"<div class=bd>{ch}</div>{bdsh}{deth}{losth}{chkh}<div class=m>v{RENDERER_VERSION}</div>")
  tlines=txt_hdr+([f"Photo backup note: {cnote}"]if cnote else[])+txt
  for p,s in((hp,page),(tp,"\n".join(tlines)+"\n")):p.write_text(s,encoding="utf-8")
  jp.write_text(json.dumps(data,ensure_ascii=True,indent=2)+"\n",encoding="utf-8")
  pg=_page_build(data);cp.write_text(pg["single"],encoding="utf-8")
  write_page_publish(out_dir/f"board-{tag}.publish",pg)
 write_files(crop_mark(crop_h))
 if not money_unv:
  snap_pays=[{
  "payment_id":(p.get("payment_id")or "").strip()or f"P-{pidx+1}",
  "source_ref":(p.get("source_ref")or "").strip(),
  "invoice_id":iid,"invoice_row_id":_pay_rid(p),"job_id":p.get("job_id",""),
  "amount":ms(a),"received_on":pr.isoformat()if pr else "",
  "how_known":p.get("how_known",""),"parked":pidx in ppid,"is_refund":a<0,
  }for pidx,p,pr,a,iid in vpays]
  lg_out={
  "version":2,"asOf":as_of.isoformat(),"checkedAt":ref_at,
  "sources":{
  "invoices":{"capturedAt":ref_at,"count":len(snap_invs)},
  "payments":{"capturedAt":ref_at,"count":cur_pay_cnt},
  },
  "paymentCount":cur_pay_cnt,"totalPaid":ms(cur_pay_tot),
  "moneyIn7d":ms(m7),"moneyInWeek":ms(mwk),"unpaidCount":len(unpaid),
  "unpaidOwing":ms(upa),"invoices":snap_invs,"payments":snap_pays,
  }
  (out_dir/"board-last-good-money.json").write_text(
  json.dumps(lg_out,ensure_ascii=True,indent=2)+"\n",encoding="utf-8")
  if write_sheet_snapshot:
   write_last_good_money_snapshot(sdir,lg_out,source="money_app" if mapp_on else "sheet")
 pp,br=None,next(filter(None,map(shutil.which,
 "chromium chromium-browser google-chrome google-chrome-stable".split())),None)
 if br:
  cand=out_dir/f"board-{tag}.png"
  h=min(PHOTO_CAP_H,max(1600,est_h))
  cmd=[br,"--headless=new","--no-sandbox","--disable-gpu",
  f"--window-size=560,{h}",f"--screenshot={cand}",f"file://{hp}"]
  try:
   sp.run(cmd, capture_output=True, check=True, timeout=90)
   if cand.exists():
    raw_p=cand.read_bytes()
    if len(raw_p)>=24 and raw_p[:8]==b"\x89PNG\r\n\x1a\n":
     _pw,ph=struct.unpack(">II",raw_p[16:24])
     if est_h>ph and ph!=crop_h:
      write_files(crop_mark(ph))
      sp.run(cmd, capture_output=True, check=True, timeout=90)
   pp=cand
  except(OSError,sp.SubprocessError):pass
 _REF_YR=_prev_yr
 return hp,tp,pp
def _c_qchk(d,dref,djid,qbi):
 if not qbi or dref not in qbi:return None,""
 qc=[q for q in qbi[dref]if not djid or q.get("job_id")==djid]or qbi[dref]
 dv=(d.get("quote_version")or "").strip()
 qr=next((q for q in qc if(q.get("version")or "").strip()==dv),None)if dv else None
 if qr is None and qc:
  qr=sorted(qc,key=lambda q:int(q["version"])
  if(q.get("version")or "").isdigit()else 0)[-1]
 if not qr:return None,""
 rs=[]
 if(qr.get("status")or "").strip().lower()=="superseded":
  rs.append(f"{dref} v{qr.get('version','')} superseded")
 if qr.get("checks"):rs.append(qr["checks"])
 return qr," ; ".join(rs)
def _c_pl_lbl(t,ov=None):
 if ov:
  for k in("invoice_number","invoice_id"):
   v=(ov.get(k)or "").strip()
   if v and re.match(r"^INV-[A-Za-z0-9_-]{1,24}$",v,re.I):return v
 t=(t or "").strip()
 return t if(t and re.match(r"^INV-[A-Za-z0-9_-]{1,24}$",t,re.I))else "another invoice"
def _c_pl_chk(dref,inv,ibi,sm):
 pl=(inv.get("pay_link")or "")if inv else ""
 pr=_c_pl_ok(pl,inv or{},ibi,sm.get("pay_link")or "")
 if pr and pr!="OK":
  return f"Fix blocker ({dref} pay link points to {pr}), then ask me to recheck the draft."
 if any(k in sm for k in("pay_link","payment_details","money_app_pay_link"))and(
 not pr and not(sm.get("pay_link")or "").strip()
 and not(sm.get("payment_details")or "").strip()):
  return "PAY"
 return ""
def _c_pl_ok(pl,inv,ibi,sm_pl=""):
 s=(pl or "").strip()
 if s.lower()in("","(from settings)","from settings","payment details to be added","none"):
  return ""
 sl,sml=s.lower(),(sm_pl or "").strip().lower()
 own={(inv.get(k)or "").strip().lower()
 for k in("invoice_id","invoice_number","money_app_ref")if(inv.get(k)or "").strip()}
 for pat,req in((r"\b(INV-[A-Za-z0-9_-]+)\b",0),
 (r"\b((?:XERO|MYOB|BILL)[-_][A-Za-z0-9_-]+)\b",1)):
  for m in re.finditer(pat,s,re.I):
   if(not req or own)and m.group(1).lower()not in own:return _c_pl_lbl(m.group(1))
 for rows in ibi.values():
  for _,ov in rows:
   if ov is inv or(ov.get("invoice_id")or "").strip().lower()in own:continue
   for k in("invoice_id","invoice_number","money_app_ref"):
    v=(ov.get(k)or "").strip()
    if len(v)>=4 and v.lower()in sl and v.lower()not in own:return _c_pl_lbl(v,ov)
   opl=(ov.get("pay_link")or "").strip().lower()
   if opl and opl==sl and sl!=sml:return _c_pl_lbl(ov.get("invoice_id",""),ov)
 return "OK"
def _c_uk(inv,pdn=D(0),qd=None):
 k=(inv.get("kind")or "").strip().lower()
 return((not is_credit(inv))and k!="deposit"
 and(not is_progress(inv))and(not is_final(inv,pdn,qd)))
def _c_vheld(ln,j,dn,as_of):
 vst,ws=ln.get("varStatus",""),pd(ln.get("workStarts"))
 if vst in("agreed_held","held")and(not ws or ws>as_of):return True
 if ws:return ws>as_of
 if vst in("billable","started","underway","completed","done"):return False
 jsd,jsk=pd(j.get("start_date")),lc(j,"stage_key")or lc(j,"column")
 return(not dn)and(
 (jsd and jsd>as_of)or jsk not in("underway","invoiced","paid","done"))
def _c_vhnote(ln,j,as_of):
 ws=pd(ln.get("workStarts"))
 sd=ws if(ws and ws>as_of)else None
 if not sd:
  jsd=pd(j.get("start_date"))
  if jsd and jsd>as_of:sd=jsd
 return(f"Agreed, billing starts {sd.strftime('%-d %b')}" if sd
 else "Agreed, billing held until work starts")
def _inv_chase_info(inv):
 rs=inv.get("reasons")or ""
 def mk(k):
  m=re.search(rf"(?:^|[;\n])\s*{k}\s*[:=]\s*([^;\n]+)",rs,re.I)
  return m.group(1).strip()if m else ""
 raw=(inv.get("chase")or "").strip().lower()or mk("chase").lower()
 if not raw:raw=(inv.get("reminder_status")or inv.get("chase_status")or "").strip().lower()
 m="on"
 if raw and raw not in("on","active","open"):
  if re.search(r"\b(?:dispute|disputed)\b",raw):m="dispute"
  elif re.search(r"\b(?:payment[ _]?plan|plan)\b",raw):m="plan"
  elif re.search(r"\b(?:held|hold|paused)\b",raw):m="held"
 lbl={"plan":"Payment plan","dispute":"In dispute","held":"Reminders held"}.get(m,"")
 if m=="on":return("on","","",None,"")
 raw_a=(inv.get("chase_amount")or "").strip()or mk("chase_amount")
 amt_d=dec_strict(raw_a)if raw_a else None
 amt_s=ms(amt_d)if(amt_d is not None and amt_d>0)else ""
 unt=pd((inv.get("chase_until")or "").strip()or mk("chase_until"))
 nt=clean_txt((inv.get("chase_note")or "").strip()or mk("chase_note"))
 return(m,lbl,amt_s,unt,nt)
def _inv_chase(inv):return _inv_chase_info(inv)[0]
def _st_norm(s):
 t=re.sub(r"[^a-z0-9]+"," ",(s or "").lower())
 t=re.sub(r"\b(yet|still|only|is|are|the|a|an)\b"," ",t)
 return re.sub(r"\s+"," ",t).strip()
def is_late_date(d,as_of):
 if isinstance(d,dt.datetime):d=d.date()
 if isinstance(as_of,dt.datetime):as_of=as_of.date()
 return bool(d and as_of and d<as_of)
def is_board_archived(job):
 if lc(job,"status")!="active":return False
 ba=lc(job,"board_archived")
 if ba in("yes","true","1","archived"):return True
 if ba=="no":return False
 if lc(job,"archived")in("yes","true","1"):return True
 return bool(ARCH_RE.search(job.get("notes")or ""))
def _stage_entered(job):
 d=pd(job.get("stage_entered_on"))
 if d:return d
 m=STAGE_ENT_RE.search(job.get("notes")or "")
 return pd(m.group(1))if m else None
def _decode_crew_note(raw):
 s=(raw or "").strip()
 if s.startswith('"'):
  try:
   v=json.loads(s)
   if isinstance(v,str):return v
  except Exception:pass
 return re.sub(r"\\u003b",";",s,flags=re.I)
def _crew_note(job):
 v=(job.get("crew_note")or "").strip()
 if v:return clean_txt(v)
 nt=job.get("notes")or ""
 mb=CREW_NOTE_BLK_RE.search(nt)
 if mb:return clean_txt(mb.group(1))
 m=CREW_NOTE_RE.search(nt)
 return clean_txt(_decode_crew_note(m.group(1)))if m else ""
def _strip_e1_notes(raw):
 s=CREW_NOTE_BLK_RE.sub("",raw or "")
 s=STAGE_ENT_RE.sub("",s)
 s=CREW_NOTE_RE.sub("",s)
 parts=[p.strip()for p in re.split(r"\s*;\s*",s)if p.strip()]
 return "; ".join(parts)
def _ood_lbl(dl,desc,ons):
 ds=plur(dl,"day")
 d_l=(desc or "").strip()
 n_l=(ons or "").strip()
 if d_l.lower().startswith("next:") or (n_l and n_l.lower() in d_l.lower()):
  return f"{ds} late ({d_l})"
 return f"{ds} late ({d_l}; next: {n_l})" if n_l else f"{ds} late ({d_l})"
def _col_meta(col_name,lcols,job):
 cn=(col_name or "").strip().lower()
 sk=stage_for(col_name,lcols,job)
 cr=next((c for c in lcols if(cn and lc(c,"name")==cn)or(sk and lc(c,"stage_key")==sk)),None)
 if not cr:return None,0,""
 try:sd=max(0,int(str(cr.get("stuck_after_days")or "0").strip()))
 except ValueError:sd=0
 return cr,sd,(cr.get("stuck_rule")or "").strip()
def _is_vague_next(ns):
 s=re.sub(r"\s+"," ",(ns or "").strip().lower()).strip(".!? ")
 return(not s)or s in VAGUE_NS
def _stage_action_due(col_row,col_name,stuck_rule,ns,ndue):
 if not _is_vague_next(ns):return f"{ns} (due {ndue})" if ndue else ns
 rl=stuck_rule.lower()
 sk=lc(col_row,"stage_key")if col_row else ""
 if "no next step" in rl:return "Set a next step"
 if "no start" in rl or "book" in rl:return "Call the client to book a date"
 if "cold" in rl or "quote" in rl:return "Follow up the quote"
 if "overdue" in rl or "late" in rl:
  return "Follow up the overdue invoice" if sk=="invoiced" else "Follow up what is overdue"
 if "file" in rl or "archive" in rl:return "Check if ready to file off the board"
 if "deposit" in rl:return "Follow up the deposit"
 if "contract" in rl:return "Follow up the signed contract"
 if "visit" in rl:return "Call the client to book a site visit"
 if stuck_rule:return f"Check {stuck_rule} and set a next step"
 by_sk={
 "lead":"Call the client and set a next step",
 "site_visit":"Call the client to book a site visit",
 "quote":"Send or follow up the quote",
 "accepted":"Call the client to book a date",
 "contract":"Follow up the contract and set a next step",
 "underway":"Check progress and set a next step",
 "invoiced":"Follow up payment or set a next step",
 "paid":"Confirm work is finished and set a next step",
 "done":"Check if ready to file off the board",
 }
 return by_sk.get(sk,"Set a next step")
def _require_owner_board(requester_role="owner",**legacy):
 if legacy:
  raise PermissionError(
  "Board access is owner-only; non-owner board modes have been removed.")
 if(requester_role or "").strip().lower()!="owner":
  raise PermissionError(
  "Board access is owner-only; crews and non-owners cannot view the board.")
def _build_reopened_arch(jobs_all,ijob,pbi_idx,money_unv,ref_at,tsfx,bds,border):
 if money_unv:return[],"",0
 reopened_arch,roa_rows=[],[]
 for j in jobs_all:
  if not is_board_archived(j):continue
  jid=j.get("job_id","")
  all_ia=ijob.get(jid,[])
  sl_a=[r for r in all_ia if r[6]=="live" and not is_credit(r[0])]
  ow_a=sum((r[3]for r in sl_a),D(0))
  if ow_a<=0:continue
  has_neg_p=any(a<0 for r in sl_a if r[5]>=0 for _px,_p,_pr,a in pbi_idx.get(r[5],[]))
  has_rev_c=any(is_credit(r[0])and r[6]=="cancelled" for r in all_ia)
  rsn_a=("payment reversal" if has_neg_p else(
  "credit reversal" if has_rev_c else "new balance owing"))
  cl_a=j.get("client_name","")or "Unknown client"
  ti_a=j.get("title","")or jid
  st_a=short_title(ti_a)
  offer_a=f"Put {cl_a}'s {st_a} ({jid}) back on the board?"
  ro_inv_rows=[{"id":r[0].get("invoice_id",""),
  "label":f"{r[0].get('invoice_id','')} ({r[0].get('kind')or 'invoice'})",
  "detail":f"Total {fm(r[1])}, Received {fm(r[2])}, Owing {fm(r[3])}",
  "amount":ms(r[3])}for r in sl_a if r[3]>0]
  rb_id=f"reopened:{jid}"
  r_ro_j=add_bd(bds,border,rb_id,"money",
  f"Reopened archived job {st_a} ({jid}, {cl_a})",fm(ow_a),ms(ow_a),ro_inv_rows,
  f"Total owing: {fm(ow_a)}{tsfx} ({st_a} {jid}, stays archived until yes)",
  window=f"Reopened archived balance as of {ref_at}")
  reopened_arch.append({"jobId":jid,"client":cl_a,"title":ti_a,"shortTitle":st_a,
  "retainedJobId":jid,"owing":ms(ow_a),"reason":rsn_a,"offer":offer_a,
  "boardArchived":True,"invoices":[r[0].get("invoice_id","")for r in sl_a if r[3]>0],
  "breakdownId":rb_id,"ref":r_ro_j,"isCallout":is_callout_job(j)})
  roa_rows.append({"id":jid,"label":f"{cl_a} - {st_a} ({jid})",
  "detail":f"{rsn_a} | {offer_a}","amount":ms(ow_a)})
 if not reopened_arch:return[],"",0
 roa_bid="reopened:archived"
 roa_tot=sum((dec(x["owing"])or D(0)for x in reopened_arch),D(0))
 roa_ref=add_bd(bds,border,roa_bid,"count","Reopened archived jobs",
 str(len(reopened_arch)),str(len(reopened_arch)),roa_rows,
 f"Total: {plur(len(reopened_arch),'archived job')} ({fm(roa_tot)} owing{tsfx})",
 window=f"Archived Done jobs with reopened balances as of {ref_at}",
 money_total=ms(roa_tot))
 return reopened_arch,roa_bid,roa_ref
RCPT_SENT_RE=re.compile(
r"receipt_sent\s*[:=]\s*((?:RC|R)-\d+)(?:\s+via\s+([A-Za-z0-9_-]+))?"
r"(?:\s+on\s+(\d{4}-\d{2}-\d{2}))?[^;\n]*",re.I)
def _strip_bot_notes(s):
 rc=[]
 for m in RCPT_SENT_RE.finditer(s):
  c=(m.group(2)or "").lower()
  vb=("emailed" if c=="email" else("sent by SMS" if c in("sms","text")
  else(f"sent via {m.group(2)}" if c else "sent")))
  ds=fd(pd(m.group(3)))if m.group(3)else ""
  rc.append(f"Receipt {m.group(1).upper()} {vb}"+(f" {ds}" if ds else ""))
 return BOT_NOTE_RE.sub("",RCPT_SENT_RE.sub("",s)),rc
def _inv_rid_raw(inv):
 raw=(inv.get("row_id")or "").strip()
 if raw:return raw
 for k in("reasons","notes","checks"):
  m=ROW_ID_RE.search(inv.get(k)or "")
  if m:return m.group(1)
 return ""
def _inv_sep_lbl(inv):
 raw=(inv.get("reasons")or "").strip()
 if not raw:return ""
 ms_d,cl=DUP_SEP_RE.search(raw),_clean_owner_notes(raw)
 if cl:
  mp=re.search(r"separate invoice #(\d+)",cl,re.I)
  if mp:return f"Separate invoice #{mp.group(1)}"
  if ms_d:return cl
 return f"Separate invoice #{ms_d.group(1)}" if ms_d else ""
def _inv_tag(inv):
 iid,sl=inv.get("invoice_id",""),_inv_sep_lbl(inv)
 return f"{iid} - {sl}" if(iid and sl)else(iid or sl)
def _doc_tax_lbl(doc,gst_on,force_gst=False,is_quote=False):
 t=_doc_tax_state(doc,gst_on,is_quote=is_quote)
 return{"no_gst":"No GST charged","gst_free":"GST-free","unknown":"tax unknown",
 "mixed":"mixed GST"}.get(t,"inc GST" if(t=="gst" and(force_gst or not gst_on))else "")
def _rm_lbl(d,ibi,pi,ci,jmeta):
 refs=[x.strip()for x in(d.get("ref")or "").split(",")if x.strip()]
 cl=((d.get("client_name")or "").strip()
 or next((c for j in(d.get("job_id")or "").split(",")for c in[jmeta(j.strip())[0]]if c),"")
 or next((c for r in refs for _,iv in ibi.get(r,[])
 for c in[jmeta(iv.get("job_id",""))[0]or(iv.get("client_name")or "").strip()]if c),""))
 tot,ok=D(0),False
 for r in refs:
  cs=ibi.get(r,[])
  if cs:
   ix,iv=cs[0]
   t0,oc=dec(iv.get("total_inc_gst")),dec(iv.get("owing_inc_gst"))
   p0=max(pi.get(ix,D(0)),dec(iv.get("paid_inc_gst"))or D(0))+ci.get(ix,D(0))
   if t0 is not None:
    cp=max(D(0),t0-p0)
    tot,ok=tot+(cp if oc is None else max(D(0),min(oc,cp)if p0>0 else oc)),True
   elif oc is not None:
    tot,ok=tot+max(D(0),oc),True
 a=tot if ok else dec(d.get("amount_inc_gst"))
 ps=[f"Payment reminder to {cl}" if cl else "Payment reminder"]
 if len(refs)>1:ps.append(f"{len(refs)} invoices")
 if a is not None and a>0:ps.append(fm(a))
 return ", ".join(ps)
def _build_ql_ver(rows):
 ql_ver={}
 _vfr=re.compile(r"\b(variation_id|agreed_on|work_starts|status)\s*[:=]\s*([^;,\n]+)",re.I)
 _vok=("agreed","agreed_held","billable","accepted","started","underway",
 "completed","done")
 _vno=("unagreed","declined","pending","oral")
 for ln in rows:
  qid,ver=ln.get("quote_id",""),ln.get("version","")
  itm_s,bas_s,asm_s=ln.get("item",""),ln.get("based_on",""),ln.get("assumed","")
  vid,ago=(ln.get("variation_id")or "").strip(),(ln.get("agreed_on")or "").strip()
  wst,vst=(ln.get("work_starts")or "").strip(),(ln.get("status")or "").strip().lower()
  if asm_s and not(vid and ago and wst and vst):
   for fk,fv in _vfr.findall(asm_s):
    fl,val=fk.lower(),fv.strip()
    if fl=="variation_id" and not vid:vid=val
    elif fl=="agreed_on" and not ago:ago=val
    elif fl=="work_starts" and not wst:wst=val
    elif fl=="status" and not vst:vst=val.lower()
  is_var=bool(vid or vst in _vno)or "variation" in(itm_s+" "+bas_s).lower()
  if vst in _vno or not is_var:var_ok=False
  elif vst in _vok or ago:var_ok=True
  else:var_ok=is_var and("agreed" in bas_s.lower()and "unagreed" not in bas_s.lower())
  raw_r=(ln.get("rate_ex_gst","")or ln.get("rate","")).strip()
  raw_t=(ln.get("amount_ex_gst","")or ln.get("total","")).strip()
  rd_v,td_v=(dec(raw_r)if raw_r else None),(dec(raw_t)if raw_t else None)
  item={
  "line":ln.get("line",""),"item":itm_s,
  "qty":ln.get("qty",""),"unit":ln.get("unit",""),
  "rate":ms(rd_v)if rd_v is not None else raw_r,
  "total":ms(td_v)if td_v is not None else raw_t,
  "assumed":asm_s,"basedOn":bas_s,"varId":vid,"agreedOn":ago,
  "workStarts":wst,"varStatus":vst,
  "isVariation":is_var,"varAgreed":var_ok,"varHeld":False,"varHoldNote":"",
  }
  if not item["total"]and item["qty"]and item["rate"]:
   qd,rd=dec(item["qty"]),dec(item["rate"])
   if qd is not None and rd is not None:item["total"]=ms(qd*rd)
  ql_ver.setdefault((qid,ver),[]).append(item)
 return ql_ver
def _dinv(d,ibi):
 c=ibi.get(d.get("ref")or d.get("draft_id")or "",[]);j=d.get("job_id","")
 return next((x for _,x in c if not j or x.get("job_id")==j),c[0][1]if c else None)
def _ddone(d,ibi):
 if any(d.get(k)for k in"sent_on approved_at approved_hash dropped_on dropped_at".split()):return 1
 k=lc(d,"kind")
 if"credit" in k or k in"invoice deposit progress final".split():
  v=_dinv(d,ibi);return v and lc(v,"status")in"sent paid issued dropped cancelled".split()
def draft_blocker(d,inv_by_id,sm,qbi=None):
 dk=(d.get("kind")or "").strip().lower()
 dr,dj=(d.get("ref")or "").strip(),(d.get("job_id")or "").strip()
 refs=[x.strip()for x in dr.split(",")if x.strip()]if "," in dr else[dr]
 invs=[iv for r in refs for c in[inv_by_id.get(r,[])]
 for iv in[next((x for _,x in c if x.get("job_id")==dj),c[0][1]if c else None)]if iv]
 qr,q_rsn=(None,"")
 if dk in("quote","quote follow-up","quote_followup","follow-up"):
  qr,q_rsn=_c_qchk(d,dr,dj,qbi)
 ics=[x for i in invs if i.get("checks")for x in[_clean_owner_notes(i["checks"])]if x]
 irs=[x for i in invs if i.get("reasons")for x in[_clean_owner_notes(i["reasons"])]if x]
 dr_c=_clean_owner_notes(d.get("reasons"))
 rs=([q_rsn]if q_rsn else[])+ics+([dr_c]if dr_c else[])+irs
 joined=" ; ".join(rs)
 jl=joined.lower()
 is_pay_blk=any(w in jl for w in("no pay link","payment details","missing payment"))
 is_abn_blk=any(w in jl for w in("no abn","missing abn","blank abn"))
 has_blk=bool(q_rsn)or bool(ics)or any(w in jl for w in BLK_WORDS)
 if dk in("invoice","deposit","progress","final"):
  inv0=invs[0]if invs else None
  pl_msg=_c_pl_chk(dr,inv0,inv_by_id,sm)
  if pl_msg=="PAY":
   has_blk,is_pay_blk=True,True
  elif pl_msg:
   return pl_msg
 if not has_blk and(d.get("band")or "").strip().lower()=="low":
  has_blk=True
  joined=joined or "not sure about all details yet"
 sc=(d.get("score")or "").strip()
 if not has_blk and sc.isdigit()and int(sc)<65:
  has_blk=True
  joined=joined or "not sure about all details yet"
 if not has_blk:return ""
 if is_pay_blk:
  return "They need your bank details or pay link. Tell me and I'll add them."
 if is_abn_blk:
  return "They need your ABN. Tell me and I'll add it."
 return f"Fix blocker ({clean_txt(joined)}), then ask me to recheck the draft."
def inv_reason(inv,dmap):
 for k in("checks","reasons"):
  v=_clean_owner_notes(inv.get(k)or "")
  if v:return v
 d=dmap.get(inv.get("invoice_id",""))
 if d:
  if d.get("status")=="queued (after hours)":
   bb=d.get("bring_back_on")or "next send window"
   who=d.get("approved_by")or "owner"
   at=f" at {d['approved_at']}" if d.get("approved_at")else ""
   return f"approved after hours by {who}{at}; goes {bb} after a last check"
  if d.get("reasons"):return _clean_owner_notes(d["reasons"])
  if d.get("status")=="held (away)":
   bb=d.get("bring_back_on")or ""
   return f"held while away until {bb}" if bb else "held while away"
 return ""
def _quote_chase_lbl(q,job=None):
 raw=(q.get("chase_choice")or "").strip()
 if not raw:
  for s in(q.get("notes"),q.get("reasons"),(job or{}).get("notes")):
   m=re.search(r"(?:^|[;\n])\s*chase_choice\s*[:=]\s*([^;\n]+)",s or "",re.I)
   if m:raw=m.group(1).strip();break
 ps=raw.split()
 if not ps:return ""
 lb={"call":"call","extra_followup":"extra follow-up","wait_expiry":"wait until expiry"}.get(
 ps[0].lower(),"")
 if not lb:return ""
 d=pd(ps[1])if len(ps)>1 else None
 return f"{lb} {fd(d)}" if d else lb
def no_charge_info(job):
 m=NO_CHARGE_RE.search(";"+(job.get("not_needed")or ""))
 if not m:return None
 r=m.group(1).strip();k=LINKED_RE.search(r)
 return((r[:k.start()]if k else r).strip()or "no charge",k.group(1).strip()if k else "")
def _nc_links(act):
 o={}
 for j in act:
  x=no_charge_info(j)
  if x and x[1]:o.setdefault(x[1],[]).append(f"{j.get('job_id','')} ({x[0]})")
 return o
def _wo_of(all_invs):
 return[(r[0],r[1],pd(r[0].get("sent_on")),
 WO_RE.sub("",(r[0].get("reasons")or "").split(";")[0]).strip())
 for r in all_invs if is_credit(r[0])and r[6]=="live" and WO_RE.match(r[0].get("reasons")or "")]
def _closed_why(nci,wol):
 if wol:
  w=wol[-1]
  return(f"Written off as a bad debt: {fm(sum((x[1]for x in wol),D(0)))}"
  +(f" on {fd(w[2])}" if w[2]else "")+(f" - {w[3]}" if w[3]else ""))
 if nci:
  return f"No charge: {nci[0]}"+(f" (linked to {nci[1]})" if nci[1]else "")+" - nothing to bill"
 return ""
def _next_booked(v_items,as_dt):
 nx,past={},set()
 for _d,jid,_p,v,s,_e in v_items:
  if not s or not as_dt:continue
  if s<=as_dt:past.add(jid)
  elif(v.get("status")or "scheduled")=="scheduled" and(jid not in nx or s<nx[jid][0]):
   nx[jid]=(s,v.get("purpose")or "Visit")
 return nx,past
def _between(wh,nbk,past,sk,done):
 if not nbk or done or sk!="underway":return wh,""
 b=f"{'Between stages: next visit' if past else 'Next visit booked'} {fd(nbk[0].date())}"
 return(b+wh[13:]if wh.startswith("Work underway")else f"{b}; {wh[:1].lower()}{wh[1:]}",
 f"{'Between stages' if past else 'Next visit'}: {fds(nbk[0].date())}")
def _wo_group(jobs,jextra,bds,border,ref_at):
 rows,brs=[],[]
 for j in jobs:
  if not j.get("writtenOff"):continue
  for cr,amt,day,why in _wo_of(jextra[j["id"]][1]):
   cid=cr.get("invoice_id","")
   tg=next((x.get("creditFor")for x in j["invoices"]if x["id"]==cid),"")or "invoice"
   br={"id":cid,"label":f"{j['client']} | {j['id']} {j['shortTitle']} | {tg}",
   "detail":f"Credit {cid}, written off {fd(day)}"+(f" | {why}" if why else ""),"amount":ms(amt),
   **({"co":True}if j.get("isCallout")else{})}
   add_bd(bds,border,"wo:"+cid,"money",f"Written off: {tg}",fm(amt),ms(amt),[br],
   f"Written off: {fm(amt)}",window=f"Bad debt written off | As of {ref_at}")
   rows.append({"k":cid,"jobId":j["id"],"ti":f"{j['client']} - {j['shortTitle']}",
   "de":f"{tg} written off {fds(day)}"+(f": {why}" if why else ""),"am":fm(amt),"mo":ms(amt),
   "bdId":"wo:"+cid});brs.append(br)
 if not rows:return[]
 tot=sum((dec(r["mo"])for r in rows),D(0))
 add_bd(bds,border,"wo:all","money","Written off: bad debts",fm(tot),ms(tot),brs,
 f"Total written off: {fm(tot)} ({plur(len(rows),'invoice')})",
 window=f"Bad debts written off | As of {ref_at}",
 note="Closed with a credit note; not owing, not paid. Tell the bot if one is ever paid.")
 return[{"page":"Finance/Invoices","id":"i:wo","heading":f"Written off: bad debts ({len(rows)})",
 "rows":rows}]
def _cr_tax(invs):
 by={}
 for i in invs:
  if not is_credit(i):
   for k in(_inv_rid_raw(i),i.get("invoice_id")):
    if k:by.setdefault(k.strip(),i)
 for i in invs:
  kv=_p_kv(i.get("notes")or i.get("reasons")or "")
  if not is_credit(i)or any((i.get(k)or kv.get(k)or "").strip()
  for k in("tax_treatment","gst_amount")):
   continue
  tg=by.get(_credit_for(i))
  if tg and(tg.get("tax_treatment")or "").strip():i["tax_treatment"]=tg["tax_treatment"].strip()
def _and(l):return ", ".join(l[:-1])+" and "+l[-1]if len(l)>1 else "".join(l)
def _dbl_book(dbg,sched,jmeta,ft):
 nms={x:v[4][x]for v in sched for x in v[4]}
 out=[]
 for x,prs in dbg.items():
  par={}
  def f(a):
   while par.setdefault(a,a)!=a:a=par[a]
   return a
  for a,b in prs:par[f(a)]=f(b)
  grp={}
  for a,b in prs:
   for v in(a,b):grp.setdefault(f(v),set()).add(v)
  for ix in grp.values():
   dg={v:sum(v in pr for pr in prs)for v in ix}
   vs=sorted(ix,key=lambda v:(-dg[v],v));s0=min(sched[v][0]for v in vs);nm=nms.get(x,"")
   jl=list(dict.fromkeys(sched[v][2]for v in vs))
   its=[f"{sched[v][3]['purpose']} for {jmeta(sched[v][2])[0]} ({sched[v][2]}, "
   f"{ft(sched[v][0])}-{ft(sched[v][1])})"for v in vs]
   out.append((s0,nm,{"date":s0.date().isoformat(),"summary":f"Double booking on {fd(s0.date())}: "
   +(f"{nm} is booked on overlapping visits: " if nm else "")
   +f"{its[0]} overlaps {_and(its[1:])}"},
   f"{nm+', ' if nm else ''}{jl[0]} overlaps "
   +(f"{len(jl)-1} other jobs" if len(jl)>3 else _and(jl[1:])or jl[0])+f", {fds(s0.date())}"))
 out.sort(key=lambda o:(o[0],o[1]))
 return[o[2]for o in out],(f"1 double booking: {out[0][3]}" if len(out)==1
 else f"{len(out)} double bookings" if out else "")
def why_here(job,col,lcols,sl,all_invs,quotes,ipd,done,od,start_lbl,
prog_paid=False,stb=None,unv=False,unv_what="",unv_paid=False,
is_credited=False,lg_ow=None,inv_unv=False,
bad_fin=False,bad_paid=False,pend_ref=False,q_dec=None,prog_unp=False,c_badges=None,ovr=""):
 has_final=any(is_final(r[0],r[2],q_dec)for r in sl)
 has_df=any(inv_state(r[0],r[2])=="draft"
 and(r[0].get("kind")or "").lower()!="deposit" and not is_credit(r[0])for r in all_invs)
 has_dd=any(inv_state(r[0],r[2])=="draft"
 and(r[0].get("kind")or "").lower()=="deposit" for r in all_invs)
 has_dep=any(inv_state(r[0],r[2])=="live"
 and(r[0].get("kind")or "").lower()=="deposit" for r in all_invs)
 if unv:
  w=unv_what or "money"
  if unv_paid:return f"Paid at last check (held while checking {w})"
  if has_final:
   if lg_ow is not None and lg_ow>0:return f"Balance held ({fm(lg_ow)} owing at last check)"
   return f"Balance held while checking {w}"
  if done and inv_unv:return f"Finished (held while checking {w})"
 if pend_ref:return "Refund recorded - confirm whether to add a matching credit note"
 if bad_fin:
  return("Invoice marked paid, amount unverified" if bad_paid
  else "Invoice sent, amount unverified")
 if ovr:return ovr
 if is_credited:return "Credited in full (not paid)"
 h_uk=[r for r in sl if _c_uk(r[0],r[2],q_dec)]
 if has_final:
  oc=(job.get("open_checks")or "").strip()
  if ipd and done:return f"Paid in full, open check: {oc}" if oc else "Finished and paid in full"
  if ipd:return "Paid in full, work not finished"
  if od>0:return f"Invoice sent, still owing ({od} days overdue)"
  if c_badges:return f"Invoice sent, still owing ({', '.join(c_badges)})"
  return "Invoice sent, still owing" if done else "Invoice sent, still owing; work not finished"
 if prog_unp:
  rem=f"{fm(stb)} still to bill" if stb else "final invoice still to bill"
  return f"Finished, progress claim unpaid - {rem}" if done else f"Progress claim unpaid - {rem}"
 if prog_paid:
  rem=f"{fm(stb)} still to bill" if stb else "final invoice still to bill"
  return f"Progress claim paid - {rem}"
 if done:
  if h_uk:
   u_pd=all(r[3]==0 for r in h_uk)and any(
   r[2]>0 or(r[0].get("status")or "").strip().lower()=="paid" for r in h_uk)
   return("Finished, invoice paid - check if deposit, progress, or final" if u_pd
   else "Finished, invoice sent - check if deposit, progress, or final")
  if has_df:return "Finished, final invoice is draft only (not sent)"
  if has_dep:return "Finished, deposit only - no final invoice sent yet"
  return "Finished, no invoice sent yet"
 ck=stage_for(col,lcols,job)
 if ck=="lead":return "New lead, not visited or quoted yet"
 if ck in("site_visit","site visit"):return "At site visit stage"
 if ck=="quote":
  if any(q["status"]=="sent" for q in quotes):return "Quote sent, waiting on client"
  if any(q["status"]=="draft" for q in quotes):return "Quote drafted, not sent yet"
  return "At quote stage"
 if ck=="accepted":return "Quote accepted, next is contract or scheduling"
 if ck=="contract":return "Waiting on signed contract"
 if ck=="deposit":
  if has_dd:return "Deposit invoice is draft only (not sent)"
  return "Deposit invoice sent, waiting on payment" if has_dep else "Waiting on deposit"
 if ck=="scheduled":
  if job.get("blocked")=="yes":return "Scheduled, start held (blocked)"
  return f"Scheduled to start {start_lbl}" if start_lbl else "Scheduled, start date to set"
 if ck=="underway":
  return "Work underway (deposit in)" if has_dep else "Work underway"
 return f"In {col} stage"
def needs_eye(job,orig_col,col,lcols,sl,invs,ipd,done,as_of,
held_sh=None,money_unv=False,unv_what="",inv_unv=False,
held_al=None,is_credited=False,bad_fin=False,pend_ref=None,
q_dec=None,bms=False,stb=None):
 out=[]
 has_final=any(is_final(r[0],r[2],q_dec)for r in sl)
 h_uk=[r for r in sl if _c_uk(r[0],r[2],q_dec)]
 if done and not has_final and not bad_fin and not inv_unv and not(
  h_uk and(stb is None or stb<=0)):
  out.append("Finished, no final invoice sent yet")
 if bms:out.append("Agreed quote base missing - clarify before billing")
 for r in h_uk:
  out.append(f"{r[0].get('invoice_id','')} doesn't say whether it was a deposit, "
  "a progress claim, or the final \u2014 which was it?")
 nsl=(job.get("next_step")or "").lower()
 for x in invs:
  if x["isDraft"]:
   why=x["reason"]or("no pay link yet" if any(k in nsl for k in
   ("no pay link","payment details","blocked"))else "")
   if why:
    out.append(f"Credit note {x['id']} is on hold: {why}" if x.get("isCredit")
    else f"{x['id']} draft blocked: {why}")
  elif x.get("needsReview"):
   if x.get("badTotal"):
    bd=x.get("badTotalDisplay")or "total missing"
    out.append(f"{x['id']} ({bd}) - confirm the total")
   else:
    out.append(f"{x['id']} ({fms(x['total'])}) status '{x['status']}' "
    "- confirm status")
 if ipd and not done:out.append("Paid in full, work not finished yet")
 if has_final and not ipd and not done and not money_unv and not is_credited and not pend_ref:
  out.append("Invoiced before work is finished")
 col_sk=stage_for(col,lcols,job)
 orig_sk=stage_for(orig_col,lcols,job)
 sd=pd(job.get("start_date"))
 if sd and sd<=as_of and col_sk=="scheduled":
  out.append(f"Start date passed, still in {col}"
  +(" (blocked)" if job.get("blocked")=="yes" else ""))
 pf=pd(job.get("finish_date"))
 if pf and pf<=as_of and not done:
  out.append(f"Planned finish {fd(pf)} passed - did you finish it?")
 if orig_sk in("invoiced","paid")and not has_final and not bad_fin and not money_unv:
  out.append(f"Sheet says {orig_col}, but no final invoice is sent")
 if done and job.get("open_checks"):out.append(f"Open check: {job['open_checks']}")
 for riid,ramt in(pend_ref or[]):
  out.append(f"Refund of {fm(ramt)} on {riid} - confirm whether to add a matching credit note")
 for _pid,msg in(held_al or[]):out.append(msg)
 for pid,iid,a,_pr in(held_sh or[]):
  out.append(f"Payment {pid} ({fm(a)}) on shared {iid} needs matching - held off balance")
 if money_unv and(sl or inv_unv):
  w=unv_what or "payments"
  out.append(f"Money unverified - {w} check incomplete; reminders held")
 return list(dict.fromkeys(out))
def fmt_qline(x,ex_sfx):
 qty=f"{x['qty']} {x['unit']}".strip()
 rate=f" @ {fms(x['rate'])}" if x["rate"]else ""
 tot=f" = {fms(x['total'])}{ex_sfx}" if x["total"]else ""
 mid=f": {qty}{rate}{tot}" if(qty or rate or tot)else ""
 vtag=""
 if x.get("isVariation"):
  if x.get("varAgreed"):
   vtag=(" [Variation - agreed]"
   +(f" ({x['varHoldNote']})" if x.get("varHoldNote")else ""))
  else:
   vtag=" [Variation - unagreed]"
 return f"{x['item']}{mid}{vtag}"
def fmt_inv(x):
 st=x["statusLabel"]+(f" ({x['reason']})" if x["reason"]else "")
 idl=f"{x['id']} - {x['label']}" if x.get("label")else x["id"]
 if x.get("isCredit"):
  cf=f" for {x['creditFor']}" if x.get("creditFor")else ""
  amt_d=dec(x["total"])or D(0)
  return f"Credit note {idl} ({st}): {fm(-abs(amt_d))}{cf}"
 if x["isDraft"]:return f"{idl} ({x['kind']}, {st}): {fms(x['total'])} (not sent)"
 if x.get("badTotal"):
  rt=x.get("badTotalDisplay")or "total missing"
  pd_d=dec(x.get("paid"))or D(0)
  rcv=f"received {fm(pd_d)}, " if pd_d>0 else ""
  return f"{idl} ({x['kind']}, {st}): {rt} ({rcv}amount unverified)"
 if x.get("needsReview"):
  return f"{idl} ({x['kind']}, {st}): {fms(x['total'])} (confirm status)"
 if x["status"]=="cancelled":
  return f"{idl} ({x['kind']}, cancelled): {fms(x['total'])}"
 if x.get("unverified"):
  ul=x.get("unvLabel")or "unverified"
  return f"{idl} ({x['kind']}, {st}): {fms(x['total'])} ({ul})"
 due=f", due {x['due']}" if x["due"]else ""
 cr_s=f", credit {fms(x['credited'])}" if x.get("credited")else ""
 tx_s=f", {x['taxLabel']}" if x.get("taxLabel")else ""
 ch_s=""
 if x.get("chaseLabel"):
  ch_p=[x["chaseLabel"]]
  if x.get("chaseAmount"):ch_p.append(fms(x["chaseAmount"]))
  if x.get("chaseUntil"):ch_p.append(f"until {x['chaseUntil']}")
  if x.get("chaseNote"):ch_p.append(f"- {x['chaseNote']}")
  ch_s=f", {' '.join(ch_p)}"
 return(f"{idl} ({x['kind']}, {st}{tx_s}): {fms(x['total'])} "
 f"(received {fms(x['paid'])}{cr_s}, sent owing {fms(x['owing'])}{due}{ch_s})")
MS_COLS="line_id period source kind amount ref note as_of status basis report_ref".split()
_LGK="last_good_check"
def _cj(o):return json.dumps(o,ensure_ascii=True,sort_keys=True,separators=(",",":"))
def last_good_snapshot_rows(lg,source="sheet"):
 g=lg or{};ao=str(g.get("asOf")or "");p=ao[:7]if len(ao)>6 else ""
 ca=str(g.get("checkedAt")or "");s=(source or "sheet").strip()or "sheet"
 sm={k:g.get(k,v)for k,v in(("version",2),("asOf",ao),("checkedAt",ca),("sources",{}),
 ("paymentCount",0),("totalPaid","0.00"),("moneyIn7d",g.get("moneyInWeek","0.00")),
 ("moneyInWeek","0.00"),("unpaidCount",0),("unpaidOwing","0.00"))}
 row=lambda i,a,r,o,rr:dict(zip(MS_COLS,(i,p,s,_LGK,str(a),r,_cj(o),ca,"verified","snapshot",rr)))
 out=[row("MS-LG-CHECK",sm["unpaidOwing"],"last_good_money_check",sm,"last_good_money")]
 for rr,pf,ak,kk,xs in(("last_good_invoice","MS-LG-INV-","owing","row_id",g.get("invoices")),
 ("last_good_payment","MS-LG-PAY-","amount","payment_id",g.get("payments"))):
  for i,x in enumerate(xs.values()if isinstance(xs,dict)else(xs or[]),1):
   if isinstance(x,dict):
    k=str(x.get(kk)or(x.get("invoice_id")if kk=="row_id" else "")or i)
    out.append(row(pf+k,x.get(ak,"0.00"),k,x,rr))
 return out
def _read_lg_sheet(ms_rows):
 lr=[r for r in(ms_rows or[])if lc(r,"kind")==_LGK];sm=[]
 for i,r in enumerate(lr):
  if lc(r,"report_ref")=="last_good_money" or lc(r,"ref")=="last_good_money_check" or(
  r.get("line_id")or "").upper()=="MS-LG-CHECK":
   try:m=json.loads(r.get("note")or "")
   except(ValueError,TypeError):continue
   if isinstance(m,dict):sm.append(((str(m.get("asOf")or ""),str(r.get("as_of")or ""),i),r,m))
 if not sm:return None
 _,sr,m=max(sm,key=lambda x:x[0]);lg=dict(m)
 if not lg.get("checkedAt")and sr.get("as_of"):lg["checkedAt"]=sr["as_of"]
 ss,sa=lc(sr,"source"),(sr.get("as_of")or "").strip();iv,py=[],[]
 for r in lr:
  rr=lc(r,"report_ref")
  if lc(r,"source")!=ss or(r.get("as_of")or "").strip()!=sa or rr not in(
  "last_good_invoice","last_good_payment"):continue
  try:o=json.loads(r.get("note")or "")
  except(ValueError,TypeError):continue
  if isinstance(o,dict):(iv if rr=="last_good_invoice" else py).append(o)
 if iv or py or(_lg_inv_count(lg)==0 and int(lg.get("unpaidCount",0)or 0)==0):
  lg["invoices"],lg["payments"]=iv,py
 return lg
def write_last_good_money_snapshot(sdir,lg,source="sheet"):
 sd=Path(sdir);p=sd/"money-snapshot.csv"
 rp=p if p.exists()else(sd/"money_snapshot.csv" if(sd/"money_snapshot.csv").exists()else None)
 kp=[]
 if rp:
  with open(rp,newline="",encoding="utf-8-sig")as f:
   kp=[{k:r.get(k)or "" for k in MS_COLS}for r in csv.DictReader(f)
   if lc(r,"kind").strip()!=_LGK]
 with open(p,"w",newline="",encoding="utf-8")as f:
  w=csv.DictWriter(f,fieldnames=MS_COLS,extrasaction="ignore",lineterminator="\n")
  w.writeheader();w.writerows(kp+last_good_snapshot_rows(lg,source=source))
 return p
def _verify_exports(t,act,vpays,ppid,irid,flags,lg,chk,tm):
 imiss,ibcol,pmiss,pbcol,pmalf,href=flags
 lhr=bool(lg and isinstance(lg.get("invoices"),list))
 lim=({x["row_id"]:x for x in(lg.get("invoices")or[])
 if isinstance(x,dict)and x.get("row_id")}if lhr else{})
 lpl=(lg.get("payments")or[])if(lg and isinstance(lg.get("payments"),list))else[]
 crids=set(irid.values())
 miss=([x for x in lim.values()if x.get("state")=="live"
 and x["row_id"]not in crids]if lhr else[])
 cpt=sum((x[3]for x in vpays if x[0]not in ppid),D(0))
 cpc=sum(1 for x in vpays if x[0]not in ppid)
 ic,uc=_lg_inv_count(lg),int((lg or{}).get("unpaidCount",0)or 0)
 uow=dec((lg or{}).get("unpaidOwing"))or D(0)
 pc,pt=int((lg or{}).get("paymentCount",0)or 0),dec((lg or{}).get("totalPaid"))or D(0)
 ni,ie,ip=len(t["invoices"]),"",""
 ip_l,il_l="Invoices export (invoices.csv)","The invoices list"
 ho,ce="is header-only (0 rows) while",f"came through empty at {tm}."
 if imiss:
  ie="Invoices export missing (invoices.csv not found)"
  ip=f"{il_l} didn't come through at {tm}."
 elif ibcol:
  ie="Invoices export incomplete (missing required columns)"
  ip=f"{il_l} was missing required fields at {tm}."
 elif miss:
  if not ni:ie,ip=f"{ip_l} {ho} {len(miss)} earlier invoice(s) existed",f"{il_l} {ce}"
  else:
   ml=", ".join(x.get("invoice_id")or "an invoice" for x in miss[:5])
   ie=f"{ip_l} lost {len(miss)} row(s): {ml}"
   ip=f"{il_l} came through missing {plur(len(miss),'invoice')} ({ml}) at {tm}."
 elif ic>0 and ni<ic:
  ie=(f"{ip_l} {ho} {ic} earlier invoice(s) existed" if not ni
  else f"{ip_l} has {ni} row(s), fewer than last good count {ic}")
  ip=f"{il_l} came through {'empty' if not ni else f'incomplete ({ni} of {ic})'} at {tm}."
 elif lg and not lhr:
  if not ni and(uc>0 or uow>0 or pc>0 or pt>0 or cpc>0):
   ie,ip=f"{ip_l} {ho} earlier data existed",f"{il_l} {ce}"
  elif uc>0 and ni<uc:
   ie=f"{ip_l} has {ni} row(s), fewer than last good unpaid count {uc}"
   ip=f"{il_l} came through incomplete at {tm}."
 elif not ni and cpc>0:ie,ip=f"{ip_l} {ho} payments exist",f"{il_l} {ce}"
 epi=any((not is_credit(i))and dec_strict(i.get("total_inc_gst"))is not None and(
 lc(i,"status")=="paid" or(dec(i.get("paid_inc_gst"))or D(0))>0)for i in t["invoices"])
 epj=any((dec(j.get("paid_inc_gst"))or D(0))>0 for j in act)
 pe,pp,pl_l="","","The payments list"
 if pmiss:
  pe="Payments export missing (payments.csv not found)"
  pp=f"{pl_l} didn't come through at {tm}."
 elif pbcol:
  pe="Payments export incomplete (missing required columns)"
  pp=f"{pl_l} was missing required fields at {tm}."
 elif pmalf:
  pe="Payments export (payments.csv) has malformed amount row(s)"
  pp=f"{pl_l} had an unreadable amount at {tm}."
 elif cpc==0 and(epi or epj or pc>0):
  pe,pp=f"Payments export {ho} paid records exist",f"{pl_l} {ce}"
 elif lpl:
  cid={(p.get("payment_id")or "").strip():a for _,p,_,a,_ in vpays
  if(p.get("payment_id")or "").strip()}
  bp=[lp["payment_id"].strip()for lp in lpl if(lp.get("payment_id")or "").strip()and(
  lp["payment_id"].strip()not in cid or(dec_strict(lp.get("amount"))is not None
  and cid[lp["payment_id"].strip()]!=dec_strict(lp.get("amount"))))]
  if bp:
   bl=", ".join(bp[:5])
   pe=f"Payments export (payments.csv) missing or changed payment(s): {bl}"
   pp=f"{pl_l} was missing or changed earlier payment(s) ({bl}) at {tm}."
 elif lg and pt and not href and cpt<pt:
  pe=f"Payments total dropped from {fm(pt)} to {fm(cpt)}"
  pp=f"The payments total dropped from {fm(pt)} to {fm(cpt)} at {tm}."
 rsn="; ".join(x for x in(ie,pe)if x)
 unv=bool(rsn)
 w="invoices and payments" if(ie and pe)else("invoices" if ie else("payments" if pe else ""))
 lgs=ut=ud=ua=""
 if unv:
  ut,cs=f"I can't check {w} right now"," ".join(x for x in(ip,pp)if x)
  if lg:
   at=lg.get("checkedAt","")
   mi=fm(dec(lg.get("moneyIn7d")if "moneyIn7d" in lg else lg.get("moneyInWeek"))or D(0))
   lgs=f"Last good check: {at} - Unpaid: {uc} ({fm(uow)} owing), Money in: {mi}"
   ud=f"{cs} The money below is from {at}."
  else:
   lgs=f"No earlier complete {w} check is saved yet"
   ud=f"{cs} No earlier complete check is saved yet."
  ua=("I'm holding payment reminders and billing changes so nobody gets chased or billed twice. "
  f"Say 'check {w} now' or I'll try again on the next refresh.")if ie else(
  "I'm holding payment reminders so nobody gets chased for money they've already paid. "
  "Say 'check payments now' or I'll try again on the next refresh.")
  chk.insert(0,f"{ut}. {ud} {ua}")
 return lhr,lim,miss,ie,pe,w,ut,ud,ua,cpt,cpc,rsn,unv,lgs
def _apply_pays_credits(t,vpays,ppid,abp,ibr,ibi,sii,chk,hsh,hal,jmeta):
 pinv,pbi,alloc_app,pend_ref={},{},{},{}
 def _mark_pr(ix,p,a):
  if a<0:
   nt=p.get("notes")or ""
   if RCH_RE.search(nt)and not RCD_RE.search(nt):
    pend_ref[ix]=pend_ref.get(ix,D(0))+abs(a)
 for pidx,p,pr,a,iid in vpays:
  if pidx in ppid:continue
  pid=(p.get("payment_id")or "").strip()or f"P-{pidx+1}"
  als=abp.get(pid,[])
  if als:
   res,asum,ok_all=[],D(0),True
   for al in als:
    aa=dec_strict(al.get("amount"))
    tix=_resolve_target((al.get("invoice_row_id")or "").strip(),
    (al.get("invoice_id")or "").strip(),(al.get("job_id")or "").strip(),
    ibr,ibi,no_cred=True)
    if aa is None or aa<=0 or tix is None:ok_all=False
    else:asum+=aa
    res.append((al,aa,tix))
   if ok_all and asum==a:
    for al,aa,tix in res:
     pinv[tix]=pinv.get(tix,D(0))+aa
     pbi.setdefault(tix,[]).append(
     (pidx,{**p,"notes":al.get("notes")or p.get("notes")or ""},pr,aa))
     alloc_app.setdefault(tix,[]).append({
     "allocation_id":al.get("allocation_id",""),"payment_id":pid,"amount":ms(aa)})
   else:
    rem,tjids=a-asum,[]
    for al,_aa,tix in res:
     tj=t["invoices"][tix].get("job_id","")if tix is not None else(al.get("job_id")or "")
     if tj and tj not in tjids:tjids.append(tj)
    cl=""
    for tj in tjids:
     c_nm,_=jmeta(tj)
     if c_nm and c_nm!="Unknown client":cl=c_nm;break
    if cl:
     if rem>0:msg=f"{fmd(rem)} of {cl}'s {fmd(a)} payment not matched yet"
     elif rem<0:
      msg=(f"{cl}'s {fmd(a)} payment has {fmd(asum)} matched "
      f"({fmd(abs(rem))} over) - fix before balances clear")
     else:msg=f"{cl}'s {fmd(a)} payment has an unmatched invoice - held off balances"
    else:
     if rem>0:msg=f"{fmd(rem)} of payment {pid} ({fmd(a)}) not matched yet"
     else:msg=f"Payment {pid} ({fmd(a)}) needs matching before balances clear"
    chk.append(msg)
    for tj in tjids:hal.setdefault(tj,[]).append((pid,msg))
   continue
  p_rid=_pay_rid(p)
  if p_rid:
   tix=_resolve_target(p_rid,"","",ibr,ibi,no_cred=True)
   if tix is not None:
    pinv[tix]=pinv.get(tix,D(0))+a;pbi.setdefault(tix,[]).append((pidx,p,pr,a))
    _mark_pr(tix,p,a)
   else:
    lbl=f" on {iid}" if iid else ""
    chk.append(f"Payment {pid} ({fm(a)}){lbl} could not be matched to an invoice - held off")
   continue
  cands=[x for x in ibi.get(iid,[])
  if not is_credit(x[1])and inv_state(x[1])!="cancelled"]
  if iid not in sii and len(cands)==1:
   ix=cands[0][0]
   pinv[ix]=pinv.get(ix,D(0))+a;pbi.setdefault(ix,[]).append((pidx,p,pr,a))
   _mark_pr(ix,p,a)
  elif cands:
   mm=MATCH_RE.search(p.get("notes")or "")
   tok=mm.group(1)if mm else ""
   tix=_resolve_target(tok,"","",ibr,ibi,no_cred=True)if tok else None
   if tix is None and tok:
    hits=[(ix,iv)for ix,iv in cands if(iv.get("job_id")or "").upper()==tok.upper()]
    if len(hits)==1:tix=hits[0][0]
   if tix is not None:
    pinv[tix]=pinv.get(tix,D(0))+a;pbi.setdefault(tix,[]).append((pidx,p,pr,a))
    _mark_pr(tix,p,a)
   else:
    chk.append(f"Payment {pid} ({fm(a)}) on shared {iid} needs matching - held off balances")
    seen_sh=set()
    for _ix,iv in cands:
     sj=iv.get("job_id","")
     if sj and(sj,pid,iid)not in seen_sh:
      seen_sh.add((sj,pid,iid));hsh.setdefault(sj,[]).append((pid,iid,a,pr))
 cbi,cr_by_inv,cbd,seen_cids={},{},set(),set()
 for iidx,i in enumerate(t["invoices"]):
  if not is_credit(i)or inv_state(i,D(0))!="live":continue
  cid=(i.get("invoice_id")or i.get("invoice_number")or "").strip()
  if cid and cid.lower()in seen_cids:continue
  if cid:seen_cids.add(cid.lower())
  ca,cfor=dec_strict(i.get("total_inc_gst")),_credit_for(i)
  tix=_resolve_target(cfor,cfor,i.get("job_id",""),ibr,ibi,no_cred=True)
  if ca is None or ca<=0 or tix is None:
   cbd.add(iidx)
   chk.append(f"Review credit {i.get('invoice_id')or '?'}: invalid amount or target "
   "- held off balances")
  else:cbi[tix]=cbi.get(tix,D(0))+ca;cr_by_inv.setdefault(tix,[]).append((iidx,i,ca))
 return pinv,pbi,alloc_app,cbi,cr_by_inv,cbd,pend_ref
def _parse_pays(t,as_of,abp,chk):
 vpays,spd,ssr,sks,pmf,ppid,hrf=[],set(),set(),{},False,set(),False
 for pidx,p in enumerate(t["payments"]):
  pr=pd(p.get("received_on"))
  if pr and pr>as_of:continue
  a,iid=dec_strict(p.get("amount_inc_gst")),p.get("invoice_id","")
  if a is None:
   pmf=True;chk.append(f"Payments {p.get('payment_id')or '?'}: bad amount");continue
  pid=(p.get("payment_id")or "").strip();pid_k=pid.lower()
  if pid_k and pid_k in spd:
   chk.append(f"Payments {pid}: duplicate payment ID skipped (counted once)");continue
  sref=(p.get("source_ref")or "").strip()
  if not sref and p.get("notes"):
   ms_r=SREF_RE.search(p["notes"])
   if ms_r:sref=ms_r.group(1)
  srk=(iid.lower(),sref.lower())if sref else None
  if srk and srk in ssr:
   chk.append(f"Payments {pid or '?'}: duplicate source ref '{sref}' on {iid} skipped");continue
  hk,nts=(p.get("how_known")or "").strip().lower(),(p.get("notes")or "").lower()
  isp=any(w in nts for w in("second instalment","separate instalment","separate payment"))
  mkey=(iid.lower(),a,pr)if(iid and pr)else None
  if mkey and not isp and mkey in sks:
   prev_hk,prev_pid=sks[mkey]
   if prev_hk!=hk:
    if srk:ssr.add(srk)
    chk.append(f"Payments {pid or '?'} matches {prev_pid} ({iid}, {fm(a)} on {fd(pr)}) "
    "- counted once")
    continue
  if pid_k:spd.add(pid_k)
  if srk:ssr.add(srk)
  if mkey and mkey not in sks:sks[mkey]=(hk,pid or f"P-{pidx+1}")
  if a<0:hrf=True
  hal=bool(pid and pid in abp);p_rid=_pay_rid(p)
  if(not hal and not p_rid)and(not iid or bool(PARKED_RE.search(p.get("notes")or ""))):
   ppid.add(pidx)
   chk.append(f"Payment {pid or f'P-{pidx+1}'} ({fm(a)}) is parked unmatched "
   "- excluded from Money in and balances")
  vpays.append((pidx,p,pr,a,iid))
 return vpays,pmf,ppid,hrf
def _fmt_bds(border,bds,txt):
 bd_h=[]
 for bid in border:
  b=bds[bid];txt.append(f"[{b['ref']}] {b['title']}: {b['figure']}")
  if b["window"]:txt.append(f"  Window: {b['window']}")
  if not b["rows"]:txt.append("  (none)")
  bp=[f"<div><b>[{b['ref']}] {e(b['title'])}: {e(b['figure'])}</b></div>"]
  if b["window"]:bp.append(f"<div class=sm>{e(b['window'])}</div>")
  if not b["rows"]:bp.append("<div class='sm m'>(none)</div>")
  for r in b["rows"]:
   av=(fmt_hrs(r["hours"])if(b["kind"]=="hours" and r.get("hours"))
   else(fm(dec(r["amount"]))if r.get("amount")else ""))
   dt_s=f" | {r['detail']}" if r.get("detail")else ""
   txt.append(f"  - {r['label']}{f' | {av}' if av else ''}{dt_s}")
   bp.append(f"<div class=sm>- {e(r['label'])}{f' <b>{e(av)}</b>' if av else ''}"
   +(f" <span class=m>({e(r['detail'])})</span>" if r.get("detail")else "")+"</div>")
  for x in b["extra"]:
   ds=f" - {x['detail']}" if x.get("detail")else ""
   txt.append(f"  * {x['label']}{ds}")
   bp.append(f"<div class='sm m'>* {e(x['label'])}{e(ds)}</div>")
  if b["note"]:
   txt.append(f"  Note: {b['note']}");bp.append(f"<div class='sm m'>{e(b['note'])}</div>")
  txt.append(f"  {b['totalLabel']}");bp.append(f"<div class=tot>{e(b['totalLabel'])}</div>")
  bd_h.append(f"<div class=bdx id='b-{b['ref']}'>{''.join(bp)}</div>")
 return bd_h
def fmt_qhdr(qx):
 ver=f" v{qx['version']}" if qx.get("version")else ""
 st=(qx.get("status")or "").strip()
 sent=qx.get("sentOn")or ""
 tags=[st]if(st and not(st.lower()=="sent" and sent))else[]
 if qx.get("isCurrent")and "current" not in tags:tags.append("current")
 if qx.get("isAccepted")and "accepted" not in tags:tags.append("accepted")
 if qx.get("total"):tags.append(fms(qx["total"]))
 if qx.get("taxLabel"):tags.append(qx["taxLabel"])
 if sent:tags.append(f"sent {sent}")
 if qx.get("chaseChoice"):tags.append(qx["chaseChoice"])
 return f"Quote {qx['id']}{ver} ({', '.join(tags)})"
def add_bd(bds,order,bid,kind,title,figure,expected,rows,total_lbl,
window="",extra=None,money_total="",note=""):
 ref=len(order)+1
 bds[bid]={
 "id":bid,"ref":ref,"kind":kind,"title":title,"figure":figure,
 "expected":expected,"window":window,"rows":rows,"extra":extra or[],
 "totalLabel":total_lbl,"moneyTotal":money_total,"note":note,
 }
 order.append(bid)
 return ref
def verify_breakdowns(data):
 bds=data.get("breakdowns")or{}
 order=data.get("breakdownOrder")or[]
 if set(order)!=set(bds.keys())or len(order)!=len(bds):
  raise ValueError("Breakdown order does not match breakdowns map")
 for idx,bid in enumerate(order,1):
  b=bds[bid]
  if b.get("ref")!=idx:
   raise ValueError(f"{bid}: ref {b.get('ref')} != {idx}")
  k,exp,rows=b.get("kind"),b.get("expected",""),b.get("rows",[])
  if k=="count":
   want=int(exp)
   if len(rows)!=want:
    raise ValueError(f"{bid}: count {len(rows)} != {want}")
   if b.get("moneyTotal"):
    mt=dec(b["moneyTotal"])
    got=sum((dec(r.get("amount"))or D(0)for r in rows),D(0))
    if mt is None or got!=mt:
     raise ValueError(f"{bid}: moneyTotal {got} != {mt}")
  elif k=="money":
   want=dec(exp)
   if want is None:raise ValueError(f"{bid}: bad expected money {exp!r}")
   got=D(0)
   for r in rows:
    a=dec(r.get("amount"))
    if a is None:raise ValueError(f"{bid}: bad row amount")
    got+=a
   if got!=want:raise ValueError(f"{bid}: sum {got} != {want}")
  elif k=="progress":
   parts=exp.split("/")
   if len(parts)!=2:raise ValueError(f"{bid}: bad progress {exp!r}")
   n,m=int(parts[0]),int(parts[1])
   if len(rows)!=n:raise ValueError(f"{bid}: done steps {len(rows)} != {n}")
   rem=sum(1 for x in b.get("extra",[])if x.get("kind")=="rem")
   if n+rem!=m:raise ValueError(f"{bid}: done+rem {n+rem} != {m}")
  elif k=="max_days":
   want=int(exp)
   got=max((int(r.get("days",0))for r in rows),default=0)
   if got!=want or want<=0:raise ValueError(f"{bid}: max_days {got} != {want}")
  elif k=="hours":
   want=dec(exp)
   if want is None:raise ValueError(f"{bid}: bad expected hours {exp!r}")
   hvs=[dec(r.get("hours"))for r in rows]
   if any(v is None for v in hvs):raise ValueError(f"{bid}: bad row hours")
   if sum(hvs,D(0))!=want:raise ValueError(f"{bid}: hours sum != {want}")
  elif k=="unverified":
   if b.get("figure")!="Unverified" or not rows:raise ValueError(f"{bid}: bad unverified")
  else:raise ValueError(f"{bid}: unknown kind {k!r}")
 for h in data.get("headlines",[]):
  b=bds.get(h.get("breakdownId",""))
  if not b or b["figure"]!=h["value"]:raise ValueError(f"Headline {h.get('key')} mismatch")
  if h.get("detailBreakdownId"):
   db=bds.get(h["detailBreakdownId"])
   if not db or db["figure"]not in h.get("detail",""):
    raise ValueError(f"Headline {h.get('key')} detail mismatch")
  mx=h.get("more")
  if mx and(mx["breakdownId"]not in bds or bds[mx["breakdownId"]]["figure"]not in mx["text"]):
   raise ValueError(f"Headline {h.get('key')} more mismatch")
 for g in data.get("groups",[]):
  for r in g["rows"]:
   rb_=bds.get(r.get("bdId")or "")
   if r.get("bdId")and(not rb_ or(rb_["figure"]!=r["am"]and g["id"]!="m:cash")):
    raise ValueError(f"Group {g['id']} line {r['k']} mismatch")
 for tl in data.get("tiles",[]):
  b=bds.get(tl.get("breakdownId",""))
  if not b or b["expected"]!=str(tl["value"]):raise ValueError(f"Tile {tl.get('key')} bad")
 wb=bds.get(data.get("weekBreakdownId",""))
 if not wb or wb["expected"]!=str(len(data.get("week",[]))):raise ValueError("Week bad")
 cc={}
 for j in data.get("jobs",[]):
  ck=j["column"]
  cc[ck]=cc.get(ck,0)+1
 for c in data.get("columns",[]):
  b=bds.get(c.get("breakdownId",""))
  cnt=cc.get(c["name"],0)
  if not b or b["expected"]!=str(cnt)or c.get("count")!=cnt:
   raise ValueError(f"Column {c.get('name')} breakdown mismatch")
 if data.get("viewMode")!="owner" or not data.get("ownerOnly",True):
  raise ValueError("Owner-only board required")
 job_ids={j["id"]for j in data.get("jobs",[])}
 for j in data.get("jobs",[]):
  bi=j.get("bIds")or{}
  for mk in("invoiced","paid","owing"):
   b=bds.get(bi.get(mk,""))
   if not b or b["expected"]!=j["money"][mk]:
    raise ValueError(f"Job {j['id']} {mk} breakdown mismatch")
  if j.get("moneyChip")and not bds.get(bi.get("moneyChip","")):
   raise ValueError(f"Job {j['id']} moneyChip breakdown missing")
  if j.get("unbilledChip")and not bds.get(bi.get("unbilledChip","")):
   raise ValueError(f"Job {j['id']} unbilledChip breakdown missing")
  pb=bds.get(bi.get("progress",""))
  if not pb or pb["expected"]!=f"{j['progressN']}/{j['progressM']}":
   raise ValueError(f"Job {j['id']} progress breakdown mismatch")
  if j.get("overdueDays",0)>0:
   ob=bds.get(bi.get("overdue",""))
   if not ob or ob["expected"]!=str(j["overdueDays"]):
    raise ValueError(f"Job {j['id']} overdue breakdown mismatch")
  if j.get("stageStuck")and(j.get("daysInStage")or 0)>0:
   sb=bds.get(bi.get("stage_days",""))
   if not sb or sb["expected"]!=str(j["daysInStage"]):
    raise ValueError(f"Job {j['id']} stage_days breakdown mismatch")
  for fk,bk in(("quoted","quoted"),("estCost","est_cost"),
  ("receiptsCost","receipts_cost"),("labourCost","labour_cost"),
  ("actualCost","actual_cost"),("stillToBill","still_to_bill")):
   if j.get(fk)and dec(j[fk])is not None:
    fb=bds.get(bi.get(bk,""))
    if not fb or dec(fb["expected"])!=dec(j[fk]):
     raise ValueError(f"Job {j['id']} {fk} breakdown mismatch")
  if j.get("hoursTotal")and dec(j["hoursTotal"])is not None:
   hb=bds.get(bi.get("hours",""))
   if not hb or dec(hb["expected"])!=dec(j["hoursTotal"]):
    raise ValueError(f"Job {j['id']} hours breakdown mismatch")
  if j.get("money",{}).get("credited")and dec(j["money"]["credited"]):
   cb2=bds.get(bi.get("credits",""))
   if not cb2 or dec(cb2["expected"])!=dec(j["money"]["credited"]):
    raise ValueError(f"Job {j['id']} credits breakdown mismatch")
  if j.get("profit"):
   for pk2,fk2 in(("profit_income","revenue"),("profit_receipts","receipts"),
   ("profit_labour","labour"),("profit","profit")):
    pb2=bds.get(bi.get(pk2,""))
    pv2=j["profit"][fk2]
    if not pb2 or(pb2["expected"]!="Unverified" if pv2=="Unverified"
    else dec(pb2["expected"])!=dec(pv2)):
     raise ValueError(f"Job {j['id']} {pk2} breakdown mismatch")
 roa=data.get("reopenedArchived")or[]
 if roa:
  rb0=bds.get(data.get("reopenedArchivedBreakdownId")or "")
  if not rb0 or int(rb0["expected"])!=len(roa):
   raise ValueError("Reopened archived breakdown mismatch")
  for ra in roa:
   if ra["jobId"]in job_ids:
    raise ValueError(f"Reopened archived job {ra['jobId']} must stay hidden")
   rbj=bds.get(ra.get("breakdownId")or "")
   if not rbj or dec(rbj["expected"])!=dec(ra["owing"]):
    raise ValueError(f"Reopened archived job {ra['jobId']} owing mismatch")
 ny_t=data.get("needsYouTime")or[]
 if ny_t:
  ht_b=bds.get(data.get("heldTimeBreakdownId")or "")
  if not ht_b or int(ht_b["expected"])!=len(ny_t):
   raise ValueError("Held time Needs you breakdown mismatch")
 jm_list_chk=list((data.get("jobsMonthByPeriod")or{}).values())
 if not jm_list_chk and data.get("jobsMonth"):jm_list_chk=[data["jobsMonth"]]
 if jm_list_chk:
  for jm in jm_list_chk:
   jb0=bds.get(jm.get("breakdownId")or "")
   if not jb0 or dec(jb0["expected"])!=dec(jm["profit"]):
    raise ValueError(f"Jobs month {jm.get('period')} profit breakdown mismatch")
   for jr in jm.get("jobs",[]):
    jbx=bds.get(jr.get("breakdownId")or "")
    if not jbx or dec(jbx["expected"])!=dec(jr["profit"]):
     raise ValueError(f"Jobs month {jr.get('jobId')} breakdown mismatch")
 ms_o=data.get("moneySnapshot")
 if ms_o:
  for p in ms_o.get("periods",[]):
   if p.get("notReadYet")or(p.get("unavailable")and not p.get("hasPrior")):continue
   pb=p.get("bIds")or{}
   for pk in("income","directCosts","grossProfit","overheads","left"):
    xb=bds.get(pb.get(pk)or "")
    if not xb or dec(xb["expected"])!=dec(p[pk]):
     raise ValueError(f"Money snapshot {p['period']} {pk} breakdown mismatch")
   for ol in p.get("overheadLines",[]):
    if ol.get("breakdownId"):
     ob2=bds.get(ol["breakdownId"])
     if not ob2 or dec(ob2["expected"])!=dec(ol["amount"]):
      raise ValueError(f"Money snapshot {p['period']} overhead line mismatch")
   if p.get("isLoss"):
    sb=bds.get(pb.get("shortfall")or "")
    if not sb or dec(sb["expected"])!=dec(p["shortfall"]):
     raise ValueError(f"Money snapshot {p['period']} shortfall breakdown mismatch")
   if dec(p["income"])-dec(p["directCosts"])!=dec(p["grossProfit"]):
    raise ValueError(f"Money snapshot {p['period']} gross profit mismatch")
   if dec(p["grossProfit"])-dec(p["overheads"])!=dec(p["left"]):
    raise ValueError(f"Money snapshot {p['period']} left mismatch")
def fmt_lsrc(s,ti):
 ls=(s or "").strip().lower()
 if ls=="timesheet":
  return f"{ti['totalLabel']} {ti['sourceLabel']}" if ti else "Recorded hours"
 return "Your figure" if ls=="owner said" else(s or "")
def build_held_time(ts_all,pmap,all_jm,act_jobs):
 if not ts_all:return[],{},[]
 drafts=[r for r in ts_all if lc(r,"status")=="draft"]
 if not drafts:return[],{},[]
 act_s=sorted(act_jobs,key=lambda x:(
 0 if(x.get("stage_key")or x.get("column")or "").lower()in("underway","scheduled")else 1,
 x.get("job_id")or ""))
 cands=[_jshort(x)for x in act_s[:2]if _jshort(x)]
 by_pd,cnt_pd={},{}
 for r in ts_all:
  if lc(r,"status")=="excluded":continue
  pk=(r.get("person_id")or "",r.get("work_date")or "")
  by_pd.setdefault(pk,[]).append(r)
  if lc(r,"status")=="counted":
   hv=dec(r.get("hours"))
   if hv and hv>0:cnt_pd[pk]=cnt_pd.get(pk,D(0))+hv
 items,by_job,bd_rows=[],{},[]
 for r in drafts:
  tid,jid=r.get("time_id")or "",(r.get("job_id")or "").strip()
  pid=(r.get("person_id")or "").strip()
  pr=pmap.get(pid,{})
  own=lc(pr,"role")=="owner"
  pl="You" if own else(pr.get("name")or pid or "Someone")
  wd=pd(r.get("work_date"))
  dl=fds(wd)if wd else(r.get("work_date")or "that day")
  hv=dec(r.get("hours"))
  ht=fmt_hrs(hv)if(hv and hv>0)else "time"
  jobj=all_jm.get(jid)if jid else None
  aj=f" at {_jshort(jobj)}" if jobj else ""
  ns=clean_txt(r.get("note",""))
  nl,pk=ns.lower(),(pid,r.get("work_date")or "")
  ex_h=cnt_pd.get(pk,D(0))
  dt=ex_h+(hv if(hv and hv>0)else D(0))
  s1,e1,ov_r=_hm(r.get("start_time")),_hm(r.get("end_time")),None
  for o in by_pd.get(pk,[]):
   if o is r or(tid and o.get("time_id")==tid):continue
   os_,oe=_hm(o.get("start_time")),_hm(o.get("end_time"))
   if((s1 is not None and e1 is not None and os_ is not None and oe is not None
   and s1<oe and os_<e1)
   or(jid and o.get("job_id")==jid and not(s1 and e1 and os_))):
    ov_r=o;break
  okn=ns and "low confidence" not in nl and "draft pending" not in nl
  p1=f"You: {ht} on {dl}" if own else f"{pl}'s {ht} on {dl}"
  p2,ps=f"{p1}{aj}",(f"my {ht} on {dl}" if own else p1)
  hv_v,yl=("have" if own else "has"),("you" if own else pl)
  yp="your" if own else f"{pl}'s"
  if not jobj:
   cs=" or ".join(cands)
   t=f"{p1} has no job"
   d=(f"{yp[0].upper()}{yp[1:]} note says {ht} on {dl} "
   +(f"but not where: {cs}?" if cs else "with no job."))
   s=f'Say "{ps} was at {cands[0]}"' if cands else f"Say which job {yl} worked on {dl}"
  elif not hv or hv<=0:
   t=("You: hours" if own else f"{pl}'s hours")+f" on {dl}{aj} are missing"
   d=f"Held out of totals until you confirm {yp} hours."
   s=f"Say how many hours {yl} did on {dl}{aj}"
  elif hv>D(24)or dt>D(24)or "24 hours" in nl:
   t=(f"{p2} brings day to {fmt_hrs(dt)} (over 24 hours)"
   if(hv<=D(24)and dt>D(24)and ex_h>0)else f"{p2} is over 24 hours")
   d=(f"Day total is {fmt_hrs(dt)} on {dl} ({fmt_hrs(ex_h)} counted + {ht}) - over 24 hours."
   if(ex_h>0 and dt>D(24))
   else f"Day total is {fmt_hrs(dt)} - over 24 hours, held out of totals.")
   s=f"Say how many hours {yl} actually worked on {dl}{aj}"
  elif ov_r or any(w in nl for w in("overlap","duplicate","repeat","same time")):
   is_tm=bool(ov_r and s1 is not None and e1 is not None
   and _hm(ov_r.get("start_time"))is not None)
   if is_tm or("overlap" in nl and "duplicate" not in nl and "same time" not in nl):
    t=f"{p2} overlaps other time"
    if is_tm:
     oj=all_jm.get((ov_r.get("job_id")or "").strip())
     ot1,ot2=_ft(ov_r["start_time"]),_ft(ov_r["end_time"])
     d=(f"{pl} already {hv_v} {ot1} \u2013 {ot2} on {dl}"
     +(f" at {_jshort(oj)}" if oj else "")
     +f", overlapping {_ft(r['start_time'])} \u2013 {_ft(r['end_time'])}.")
    else:
     d=_derel(ns,dl)if okn else f"Held out of totals so {yp} time is not counted twice."
   else:
    t=f"{p2}: extra, or the same time?"
    if ov_r:
     oh=dec(ov_r.get("hours"))
     d=(f"{pl} already {hv_v} {fmt_hrs(oh)if(oh and oh>0)else 'time'} on {dl}{aj}. "
     "Is this extra, or the same time?")
    else:
     d=_derel(ns,dl)if okn else f"Held out of totals so {yp} time is not counted twice."
   s=f'Say "count {ps}" or "skip it"'
  elif hv>D(16)or dt>D(16)or "very long day" in nl:
   t,d=f"{p2} looks too high",f"Comes to {fmt_hrs(dt)} on {dl} - held until you confirm."
   s=f'Say "count {ps}" or tell me the right hours'
  else:
   t=f"{p2} needs a check"
   d=_derel(ns,dl)if okn else "Held out of totals until you confirm the details."
   s=f'Say "count {ps}{aj}" or tell me the fix'
  it={"id":tid,"jobId":jid if jobj else "","title":t,"detail":d,"say":s}
  items.append(it);bd_rows.append({"id":tid,"label":t,"detail":s})
  if jobj:by_job.setdefault(jid,[]).append(it)
 return items,by_job,bd_rows
# A timesheet line's overtime hours ("overtime 2.5 h at $93.00/h" in its note,
# written by the back end, which costs them at the overtime rate) -> (hours, rate or None).
_OT_RE=re.compile(r"\bovertime (\d+(?:\.\d+)?) h(?: at \$([\d,]+\.\d\d)/h)?")
def _ot_of(r):
 m=_OT_RE.search(str(r.get("note")or ""))
 if not m:return D(0),None
 return D(m.group(1)),(dec(m.group(2))if m.group(2)else None)
def _ot_lbl(h):return f"{fmt_hrs(h)} overtime" if h else ""
def build_job_time(rows,pmap,lc_s,lsrc_s,rc_s,ac_s,jid,job_lbl,chk,ahd=()):
 if not rows:return None,[],[],lc_s,lsrc_s,ac_s
 cnt=[(r,h)for r in rows if lc(r,"status")=="counted"
 for h in(dec(r.get("hours")),)if h and h>0]
 if not cnt:return None,[],[],lc_s,lsrc_s,ac_s
 th=oh=uc=uo=tc=unrh=uoth=toh=D(0);otc=False
 po,pm,pt,dm,hr,lcr,srcs,unr,uot,pot,aht,pah=[],{},{},{},[],[],set(),[],[],{},[],{}
 for r,h in cnt:
  pid=r.get("person_id")or "?"
  pr=pmap.get(pid,{})
  role=(pr.get("role")or "crew").strip().lower()
  pl="You" if role=="owner" else(pr.get("name")or pid)
  if pid not in pm:po.append(pid);pm[pid]=(pl,role);pt[pid]=D(0)
  pt[pid]+=h;th+=h
  oth,otr=_ot_of(r);oth=min(oth,h);toh+=oth;pot[pid]=pot.get(pid,D(0))+oth
  if role=="owner":oh+=h
  wd,rw=pd(r.get("work_date")),r.get("work_date")or ""
  wi,wl=(wd.isoformat(),fds(wd))if wd else(rw,rw)
  d2=dm.setdefault(wi,[wl,{}])[1]
  d2[pid]=d2.get(pid,D(0))+h
  rd=dec(r.get("rate"))if r.get("rate")else None
  ad=(dec(r.get("amount"))if r.get("amount")
  else((h*rd).quantize(D("0.01"))if rd is not None else None))
  if ad is not None:
   tc+=ad
   otc=otc or bool(oth)
   ots=(f", {_ot_lbl(oth)}"+(f" @ {fm(otr)}/h" if otr is not None else ""))if oth else ""
   dh=f"{fm(rd)}/h{ots} = {fm(ad)}" if rd is not None else fm(ad)+ots
   lcr.append({"id":r.get("time_id",""),"label":f"{wl} | {pl}",
   "detail":fmt_hrs(h)+(f" @ {fm(rd)}/h" if rd is not None else "")+ots,"amount":ms(ad)})
  elif role=="owner":
   uo+=h;dh="Your own time (no rate set)"+(f", {_ot_lbl(oth)}" if oth else "")
  else:
   uc+=h
   hd=dec(pr.get("default_rate"))is not None if(pr.get("default_rate")or "").strip()else 0
   dh="Not priced yet" if hd else "No rate set yet"
   if hd:
    uoth+=h
    if pl not in uot:uot.append(pl)
   else:
    unrh+=h
    if pl not in unr:unr.append(pl)
  if r.get("source"):srcs.add(r["source"].strip().lower())
  if wi in ahd:dh+=" | after hours";aht.append(wl);pah[pid]=pah.get(pid,D(0))+h
  hr.append({"id":r.get("time_id",""),"label":f"{wl} | {pl}","detail":dh,"hours":ms(h)})
 po.sort(key=lambda x:0 if pm[x][1]=="owner" else 1)
 # A person's after-hours hours show with their hours (Other > Time too)
 ppl=[{"id":p,"label":pm[p][0],"role":pm[p][1],"hoursLabel":fmt_hrs(pt[p])+"".join(
 f" (incl. {', '.join(x)})" for x in([y for y in(_ot_lbl(pot[p])if pot.get(p)else "",
 f"{fmt_hrs(pah[p])} after hours" if pah.get(p)else "")if y],)if x)}for p in po]
 days=[{"date":k,"label":dm[k][0],
 "cells":[fmt_hrs(dm[k][1][p])if p in dm[k][1]else "-" for p in po]}for k in sorted(dm)]
 jlc,lov=(dec(lc_s)if lc_s else None),False
 if jlc is not None and lsrc_s.strip().lower()not in("","timesheet"):
  if tc>0 and jlc!=tc:
   lov=True
   chk.append(f"{job_lbl}: lump labour {fm(jlc)} overlaps recorded hours {fm(tc)} "
   "- tell me which to use (not added together)")
 elif jlc is None and tc>0:
  lc_s,lsrc_s=ms(tc),"timesheet"
  if not ac_s:ac_s=ms((dec(rc_s)if rc_s else D(0))+tc)
 elif jlc is not None and not lsrc_s and tc==jlc:lsrc_s="timesheet"
 smap={"voice":"from your voice notes","file":"from your files",
 "connected app":"from connected app"}
 slbl=smap.get(next(iter(srcs)),"from recorded hours")if len(srcs)==1 else(
 "from recorded hours")
 jnm=lambda ns:ns[0]if len(ns)==1 else f"{', '.join(ns[:-1])} and {ns[-1]}"
 um=((f"Profit not final: {unr[0]}'s hours ({fmt_hrs(unrh)}) have no rate yet."
 if len(unr)==1 else f"Profit not final: {jnm(unr)} have {fmt_hrs(unrh)} with no rate yet.")
 if unr else(f"Profit not final: {jnm(uot)} ({fmt_hrs(uoth)}) not priced yet." if uot else ""))
 nts=([um]if um else[])+([f"Your own hours ({fmt_hrs(oh)}) have no rate set - margin will "
 "show before your own time."]if oh>0 and uo>0 else[])+([
 "You gave a lump labour figure too - tell me whether to use that or the recorded hours "
 "(not added together)."]if lov else[])+([f"Includes {_ot_lbl(toh)}"
 +(", costed at the overtime rate." if otc else ".")]
 if toh else[])+([f"After-hours work: {', '.join(dict.fromkeys(aht))}."]if aht else[])
 ti={"totalHours":ms(th),"totalLabel":fmt_hrs(th),"sourceLabel":slbl,
 **({"overtimeHours":ms(toh)}if toh else{}),
 "ownerHours":ms(oh),"unpricedCrewHours":ms(uc),"profitPartial":uc>0,
 "beforeOwnTime":oh>0 and uo>0,"lumpOverlap":lov,
 "people":ppl,"days":days,"notes":nts}
 return ti,hr,lcr,lc_s,lsrc_s,ac_s
def _st_dup(cand,base):
 cn,bn=_st_norm(cand),_st_norm(base)
 if not cn or not bn:return False
 if cn==bn or cn in bn or bn in cn:return True
 if re.search(r"\b(?:inv|cn|p|q|d)-\d",cand,re.I)or re.search(
 r"draft blocked|is on hold|passed|overdue|matching",cn):return False
 p_fn=lambda s:("paid in full" in s)and("not finished" in s or "underway" in s)
 f_fn=lambda s:("finished" in s)and bool(re.search(
 r"no final invoice|no invoice sent|draft|not sent",s))
 i_fn=lambda s:("invoice" in s)and("not finished" in s or "before work" in s)
 if(p_fn(bn)and p_fn(cn))or(f_fn(bn)and f_fn(cn))or(i_fn(bn)and i_fn(cn)):return True
 bw=set(bn.split())
 return all(w in bw for w in re.sub(r"\bunderway\b","not finished",cn).split())
def dedup_status(why,eye,pnote):
 seen=[why]if why else[]
 eye_out=[]
 for it in(eye or()):
  if it and not any(_st_dup(it,b)for b in seen):
   eye_out.append(it)
   seen.append(it)
 p_out=pnote if(pnote and not any(_st_dup(pnote,b)for b in seen))else ""
 return eye_out,p_out
_SENT="\x00"
_URL_CHAR="[^\\s<>\"'`\\)\\]\\},;|\u201c\u201d\u2018\u2019]"
_URL_SEMI=(
";(?!home_app_url(?:_source)?(?![A-Za-z0-9_]))"
"[A-Za-z0-9_.-]+="+_URL_CHAR+"*"
)
_URL_BODY="(?:"+_URL_CHAR+"|"+_URL_SEMI+")+"
_URL_OPT="(?:"+_URL_CHAR+"|"+_URL_SEMI+")*"
_TLDS=(
"com|net|org|co|io|app|au|nz|uk|us|ca|dev|cloud|ai|biz|info|edu|gov"
"|me|tv|gg|xyz|site|online|tech|store|trade|trades|build|work|jobs"
"|pro|example|test|local|invalid"
)
_URL_TOK_RE=re.compile(
"(?:"
"[a-z][a-z0-9+.-]*:(?:\\\\?/){2}"+_URL_BODY+
"|(?:javascript|data):"+_URL_BODY+
"|(?<![a-z0-9:/])(?:\\\\?/){2}[a-z0-9][a-z0-9.-]*\\.[a-z]{2,}"
"(?:[:?#]"+_URL_OPT+"|\\\\?/"+_URL_OPT+")?"
"|(?<![a-z0-9_@.-])www\\.[a-z0-9-]+(?:\\.[a-z0-9-]+)+(?::\\d+)?"
"(?:[?#]"+_URL_OPT+"|\\\\?/"+_URL_OPT+")?"
"|(?<![a-z0-9_@.-])(?:[a-z0-9-]+\\.)+(?:"+_TLDS+")(?:\\.[a-z]{2})?"
"(?::\\d+)?(?:[?#]"+_URL_OPT+"|\\\\?/"+_URL_OPT+")"
"|(?<![a-z0-9_@.-])(?:[a-z0-9-]+\\.)+(?:"+_TLDS+")(?:\\.[a-z]{2})?"
"(?::\\d+)?(?![a-z0-9_-]|\\.[a-z0-9])"
"|(?<![a-z0-9_.-])(?:\\d{1,3}(?:\\.\\d{1,3}){3}|localhost)"
"(?::\\d+(?:\\\\?/"+_URL_OPT+")?|\\\\?/"+_URL_OPT+")"
")",
re.I,
)
_JOB_APP_DOMAINS=frozenset(
"tradifyhq.com tradify.com tradify.com.au tradify.co.nz servicem8.com fergus.com "
"fergusapp.com aroflo.com aroflo.com.au getjobber.com jobber.com".split())
_JOB_APP_SLUGS=frozenset(
"tradify tradifyhq servicem8 fergus fergusapp aroflo jobber getjobber".split())
_JOB_APP_PFXS=("simpro","aroflo","tradify","servicem8","fergus","jobber")
_SHARED_DOMAINS=frozenset(
"google.com googleapis.com amazonaws.com azurewebsites.net herokuapp.com vercel.app "
"netlify.app github.io pages.dev dropbox.com microsoft.com apple.com icloud.com "
"cloudflare.com example.com localhost".split())
_GENERIC_APP_WORDS=frozenset(
"board none other job jobs app sheet web http https www service trade trades work "
"field cloud home portal office mobile pro link url".split())
_APP_FILLER=frozenset(
"see view open link url href web page portal site here at in on to via for from the "
"this that check go click visit job jobs app http https www please use find follow".split())
_REF_FILLER=_APP_FILLER|frozenset(
"ref reference id number no record card details read more info".split())
_UUID_RE=re.compile(
r"^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$",re.I)
_SLBL=r"[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?"
_SIMPRO_H=re.compile(rf"^{_SLBL}\.simprosuite\.com$")
_SIMPRO_L=re.compile(rf"^{_SLBL}$")
_SAFE_ID=re.compile(r"^[A-Za-z0-9_-]+$")
_HOST_OK=re.compile(r"^[a-z0-9.-]+$")
_JOBBER_H=frozenset(("secure.getjobber.com","app.getjobber.com"))
_JOBBER_BAD=frozenset(
"share token auth login signin password pw reset invite magic secret key "
"oauth callback session".split())
def norm_home_app_key(raw_app):
 s=re.sub(r"[^a-z0-9]+","",(raw_app or "").strip().lower())
 return s if s in("servicem8","simpro","jobber")else ""
def norm_home_url_source(raw_src):
 s=(raw_src or "").strip().lower()
 if s in("owner-approved","owner_approved"):return "owner-approved"
 return "owner" if s=="owner" else("connector" if s in("connector","sync")else "")
def has_jobber_connector(connections=None):
 return any(isinstance(c,dict)and norm_home_app_key(c.get("app"))=="jobber"
 and "connector" in(c.get("how")or "").lower()for c in(connections or()))
def _key_pat(name):
 return(
 "(?:\\*\\*|__)?"
 "(?:\""+name+"\"|'"+name+"'|`"+name+"`"
 "|\u201c"+name+"\u201d|\u2018"+name+"\u2019|"+name+")"
 "(?:\\*\\*|__)?"
 )
_URL_KEY_P=_key_pat("home_app_url")
_SRC_KEY_P=_key_pat("home_app_url_source")
_ID_KEY_P=_key_pat("home_app_job_id")
_TAIL_HOME_URL_RE=re.compile(
"(?<![A-Za-z0-9_])"+_URL_KEY_P+
"(?:[ \t]*[:=](?:\\*\\*|__)?[ \t\n]*(?:[-*][ \t]+)?|[ \t]+)"
"(?:\\[[^\\r\\n\\[\\]]*\\]\\([ \t]*|[<\"'`(\\[\u201c\u2018][ \t]*)*$",re.I)
def _wrap_val_pat(w):
 ps=('""',"''","``","<>","()","[]","\u201c\u201d","\u2018\u2019")
 return "(?:"+"|".join(re.escape(a)+"[ \t]*"+w+"?[ \t]*"+re.escape(b)
 for a,b in ps)+"|"+w+")"
_SRC_WORDS_P="(?:owner[-_]approved|owner|sync|connector|manual|import|sheet|none|null|n/a)"
_BDRY="(?=$|[\\s;,|\\}\\]\\)])"
def _lbl_re(kp,wp,opt):
 return re.compile(
 "(?<![A-Za-z0-9_])"+kp+"(?:[ \t]*[:=](?:\\*\\*|__)?(?:[ \t\n]*(?:[-*][ \t]+)?"
 "[<\"'`(\\[\u201c\u2018]?[ \t]*\x00|[ \t\n]*(?:[-*][ \t]+)?"+_wrap_val_pat(wp)+_BDRY+
 "|[ \t]*(?=$|\n|[;,|\\}\\]\\)]))"+("?" if opt else "")+
 "|[ \t\n]*\x00|[ \t]+"+wp+_BDRY+")",re.I)
_STRIP_SRC_RE=_lbl_re(_SRC_KEY_P,_SRC_WORDS_P,True)
_STRIP_ID_RE=_lbl_re(_ID_KEY_P,"[A-Za-z0-9_/-]+",True)
_STRIP_URL_LBL_RE=_lbl_re(_URL_KEY_P,"(?:none|null|n/a)",False)
_MD_SENT_RE=re.compile(r"\[[^\r\n\[\]]*\]\([ \t]*\x00[ \t]*\)")
_Q_SENT_RES=tuple(re.compile(f"{a}[ \t]*\x00[ \t]*{b}")for a,b in(
("<",">"),('"','"'),("'","'"),("`","`"),("\u201c","\u201d"),("\u2018","\u2019")))
_B_SENT_RES=(
re.compile(r"\{[ \t\n,;|]*\x00(?:[ \t\n,;|]*\x00)*[ \t\n,;|]*\}"),
re.compile(r"\([ \t,;|]*\x00(?:[ \t,;|]*\x00)*[ \t,;|]*\)"),
re.compile(r"\[[ \t,;|]*\x00(?:[ \t,;|]*\x00)*[ \t,;|]*\]"),
)
_SENT_ADJ_RE=re.compile(r"\x00(?:[ \t]*[;|,]?[ \t]*\x00)+")
_SENT_JSON_TRAIL_RE=re.compile(r",[ \t\n]*\x00(?=[ \t\n]*\})")
_SENT_JSON_LEAD_RE=re.compile(r"(?<=\{)[ \t\n]*\x00[ \t\n]*,")
_SENT_JSON_MID_RE=re.compile(r",[ \t\n]*\x00[ \t\n]*,")
_SENT_LINE_RE=re.compile(r"([ \t]*[;|,][ \t]*)?\x00([ \t]*[;|,][ \t]*)?")
_SENT_DASH_RE=re.compile("[ \t]+[-\u2013\u2014][ \t]+\x00(?=[ \t]*$)")
_SENT_BULLET_RE=re.compile(r"^[ \t]*[-*][ \t]+\x00[ \t;|,]*$")
_APP_DISP={"servicem8":"ServiceM8","tradify":"Tradify",
"simpro":"simPRO","jobber":"Jobber"}
def app_display(raw_app):
 s=(raw_app or "").strip()
 al=s.lower()
 return "" if(not al or al=="board")else _APP_DISP.get(al,s)
def _tokenize_urls(text):
 tokens,last=[],0
 for m in _URL_TOK_RE.finditer(text):
  s,e=m.start(),m.end()
  tok=m.group(0)
  while tok and tok[-1]in ".:!?\\":
   tok=tok[:-1]
   e-=1
  if not tok:continue
  if s>last:tokens.append(("TEXT",text[last:s]))
  tokens.append(("URL",tok))
  last=e
 if last<len(text):tokens.append(("TEXT",text[last:]))
 return tokens
def _norm_url_tok(tok):
 s=(tok or "").replace("\\/","/").strip()
 pfx,rest=(s.split("://",1)[0].lower()+"://",s.split("://",1)[1])if "://" in s else(
 ("//",s[2:])if s.startswith("//")else("",s))
 ps=re.split(r"([/?#])",rest,maxsplit=1)
 return pfx+ps[0].lower()+"".join(ps[1:]).rstrip("/")
def _url_host_and_scheme(tok):
 s=(tok or "").replace("\\/","/").strip()
 if "://" in s:
  sc,rest=s.split("://",1);sc=sc.lower()
 elif s.startswith("//"):sc,rest="",s[2:]
 elif s.lower().startswith(("javascript:","data:")):return s.split(":",1)[0].lower(),""
 else:sc,rest="",s
 h=re.split(r"[/?#]",rest,maxsplit=1)[0]
 if "@" in h:h=h.rsplit("@",1)[1]
 if ":" in h:h=h.split(":",1)[0]
 return sc,h.lower().strip(".")
def _add_app_host(hosts,host):
 h=(host or "").lower().strip(".")
 if not h or h in _SHARED_DOMAINS:return
 hosts.add(h);ps=h.split(".")
 b=(".".join(ps[-3:])if len(ps)>=3 and ps[-2]in("com","co","net","org","gov","edu")
 and len(ps[-1])==2 else(".".join(ps[-2:])if len(ps)>=2 else ""))
 if b and b not in _SHARED_DOMAINS:hosts.add(b)
def _add_app_slugs(slugs,name):
 s=(name or "").strip().lower()
 if not s or s=="board":return
 j=re.sub(r"[^a-z0-9]+","",s)
 if len(j)>=3 and j not in _GENERIC_APP_WORDS:slugs.add(j)
 for w in re.split(r"[^a-z0-9]+",s):
  if len(w)>=4 and w not in _GENERIC_APP_WORDS:slugs.add(w)
def _is_job_app_url(tok,app_hosts,app_slugs):
 sc,h=_url_host_and_scheme(tok)
```
