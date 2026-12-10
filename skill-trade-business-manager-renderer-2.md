**Skill split instructions.** Load only for a first-use write or rewrite of the board, with all five renderer skills (`trade-business-manager-renderer-1` to `-renderer-5`, in order), by the steps at the top of part 1. This is part 2 of 5: write every line of its fenced `python` block, each line followed by exactly one newline character, to `part-2.py`. It must be 93,041 bytes, SHA-256 `12aed5779c13211915111c843118d15af28f9e3e81dee20d5c8835bd94ce07c8`.

```python
style={{display:"flex", flexWrap:"wrap", gap:top ? 2 : 6,
marginTop:top ? 10 : 8, paddingBottom:top ? 0 : 4,
borderBottom:top ? "1px solid " + u.brd : 0}}>
{ls.map((x) => { const a = x === on; return (<button key={x} type="button" role="tab"
aria-selected={a} data-tab={top ? x : undefined} data-sub={top ? undefined : x}
onClick={() => set(x)} style={{flex:"0 0 auto", minHeight:top ? 44 : 40, whiteSpace:"nowrap",
cursor:"pointer", fontFamily:u.ff, color:a ? u.acc : u.pri, fontWeight:a ? 700 : 500,
...(top ? { padding:"8px 6px", background:"transparent", border:0, fontSize:14,
borderBottom:"3px solid " + (a ? u.acc : "transparent") } : { padding:"6px 14px", fontSize:14,
borderRadius:20, border:"1px solid " + (a ? u.acc : u.brd), background:a ? u.accSub : u.elev })}}>
{x}</button>); })}</div>); };
//@end

//@late
K.FullJobPanel =
function FullJobPanel(p: { j: Job; close: () => void; fbId: string; openFb: (id: string) => void;
dialogRef: { current: HTMLDivElement | null }; topCloseRef: { current: HTMLButtonElement | null };
bg: string; elev: string; sub: string; pri: string; mut: string; brd: string; brdStr: string;
acc: string; accSub: string; ff: string; radMd: number; radLg: number; bdBox: CSSProperties }) {
const { j, close, fbId, openFb, dialogRef, topCloseRef, bg, elev, sub, pri, mut, brd, brdStr,
acc, accSub, ff, radMd, radLg, bdBox } = p;
const stop = (ev: MouseEvent<HTMLDivElement>) => ev.stopPropagation();
const stopA = (ev: MouseEvent<HTMLAnchorElement>) => ev.stopPropagation();
const hitFb = (id: string) => (ev: MouseEvent<HTMLButtonElement>) => {
ev.stopPropagation(); openFb(fbId === id ? "" : id); };
const closeBtn: CSSProperties = { minHeight:44, padding:"8px 16px", borderRadius:radMd,
border:"1px solid " + brdStr, background:elev, color:pri, fontFamily:ff, fontSize:15,
fontWeight:600, cursor:"pointer" };
const actLink: CSSProperties = { display:"inline-flex", flexDirection:"column",
alignItems:"center", justifyContent:"center", minHeight:48, padding:"8px 12px",
borderRadius:radMd, border:"1px solid " + brd, background:elev, color:pri,
textDecoration:"none", fontSize:14, fontWeight:600, flex:"1 1 110px", textAlign:"center" };
const figBtn = (act: boolean): CSSProperties => ({ background:act ? accSub : "transparent",
border:0, borderBottom:"2px dotted " + acc, borderRadius:4, padding:"6px 6px", minHeight:40,
cursor:"pointer", fontFamily:ff, fontSize:16, fontWeight:700, color:acc,
fontVariantNumeric:"tabular-nums", whiteSpace:"nowrap" });
const secCard: CSSProperties = { background:elev, border:"1px solid " + brd, borderRadius:radLg,
marginTop:8, overflow:"hidden" };
const secH: CSSProperties = { fontSize:17, fontWeight:700, margin:"18px 0 0", color:pri };
const tbl: CSSProperties = { width:"100%", borderCollapse:"collapse", fontSize:15 };
const thC: CSSProperties = { padding:"10px 12px", textAlign:"left", fontWeight:500,
borderTop:"1px solid " + brd, verticalAlign:"baseline" };
const tdN: CSSProperties = { padding:"10px 12px", textAlign:"right", whiteSpace:"nowrap",
borderTop:"1px solid " + brd, fontVariantNumeric:"tabular-nums", verticalAlign:"baseline" };
const dayTh: CSSProperties = { ...thC, whiteSpace:"nowrap", position:"sticky", left:0,
background:elev, zIndex:1, borderRight:"1px solid " + brd };
const bt = (i: number) => ({ borderTop:i ? "1px solid " + brd : 0 });
const smM: CSSProperties = { fontSize:13, color:mut };
const padM: CSSProperties = { ...secCard, padding:"12px 14px", color:mut };
const tCrew = j.time && j.time.people.find((tp) => tp.role !== "owner");
const tEx = tCrew ? tCrew.label.split(" ")[0] + " did 3 hours on Wednesday"
: (j.time ? "I did 3 hours on Wednesday" : "change Wednesday to 3 hours");
const telHref = j.clientPhone ? "tel:" + j.clientPhone.replace(/[^+0-9]/g, "") : "";
const mapHref = j.siteAddress ? "https://maps.google.com/?q=" +
encodeURIComponent(j.siteAddress) : "";
const diffC = j.clientContact && j.clientContact.toLowerCase() !== j.client.toLowerCase();
const fb = fbId ? DATA.breakdowns[fbId] || XB[fbId] : undefined;
const progBids = [j.bIds.progress, j.bIds.overdue, j.bIds.stage_days].filter(Boolean);
const moneyBids = [j.bIds.quoted, j.bIds.invoiced, j.bIds.paid, j.bIds.credits, j.bIds.owing,
j.bIds.still_to_bill].filter(Boolean);
const costBids = [j.bIds.est_cost, j.bIds.receipts_cost, j.bIds.labour_cost,
j.bIds.actual_cost].filter(Boolean);
const profBids = [j.bIds.profit_income, j.bIds.profit_receipts, j.bIds.profit_labour,
j.bIds.profit].filter(Boolean);
const unagreed: QL[] = [];
j.quotes.forEach((qx) => qx.lines.forEach((ln) => {
if (ln.isVariation && !ln.varAgreed) unagreed.push(ln); }));
const hasCosts = !!(j.estCost || j.receiptsCost || j.labourCost || j.actualCost);
const taxLbl = DATA.taxSuffix ? DATA.taxSuffix.trim() : "";
const jMoneyTaxLbl = j.moneyHeadingTax !== undefined ? j.moneyHeadingTax : taxLbl;
const exLbl = DATA.exSuffix ? DATA.exSuffix.trim() : "";
const mRows: { k: string; lbl: string; val: string; bid: string }[] = [];
if (j.quoted && j.bIds.quoted) mRows.push({ k:"q", lbl:"Quoted", val:fmtDisp(j.quoted),
bid:j.bIds.quoted });
mRows.push({ k:"i", lbl:"Sent invoiced", val:fmtDisp(j.money.invoiced), bid:j.bIds.invoiced });
mRows.push({ k:"p", lbl:"Received", val:fmtDisp(j.money.paid), bid:j.bIds.paid });
if (j.money.credited && Number(j.money.credited) > 0 && j.bIds.credits) mRows.push({ k:"c",
lbl:"Credits", val:"-" + fmtDisp(j.money.credited), bid:j.bIds.credits });
mRows.push({ k:"o", lbl:"Sent owing", val:fmtDisp(j.money.owing), bid:j.bIds.owing });
if (j.stillToBill && j.bIds.still_to_bill) mRows.push({ k:"s", lbl:"Still to bill",
val:fmtDisp(j.stillToBill), bid:j.bIds.still_to_bill });
const cRows: { k: string; lbl: string; sub?: string; val: string; bid: string }[] = [];
if (j.estCost && j.bIds.est_cost) cRows.push({ k:"ec", lbl:"Estimated cost",
val:fmtDisp(j.estCost), bid:j.bIds.est_cost });
if (j.receiptsCost && j.bIds.receipts_cost) cRows.push({ k:"rc", lbl:"Receipts",
val:fmtDisp(j.receiptsCost), bid:j.bIds.receipts_cost });
if (j.labourCost && j.bIds.labour_cost) cRows.push({ k:"lc", lbl:"Labour cost",
sub:j.labourSourceLabel || "", val:fmtDisp(j.labourCost), bid:j.bIds.labour_cost });
if (j.actualCost && j.bIds.actual_cost) cRows.push({ k:"ac",
lbl:j.costMismatch ? "Cost mismatch (summed)"
: (j.costPartial ? "Recorded so far" : "Actual cost"),
sub:j.costMismatch ? "Saved total " + fmtDisp(j.typedActualCost || "") + " disagrees"
: (j.costPartial && j.costMissing.length > 0 ? "Missing: " + j.costMissing.join(", ") : ""),
val:fmtDisp(j.actualCost), bid:j.bIds.actual_cost });
const eyeOut = j.eyeExtra || j.needsEye;
const pOut = j.progressNoteExtra !== undefined ? j.progressNoteExtra : j.progressNote;
const jp = j.profit;
return (<div ref={dialogRef} role="dialog" aria-modal={true} tabIndex={-1}
aria-labelledby={"full-job-title-" + j.id} data-full-job={j.id} onClick={stop}
style={{position:"fixed", inset:0, zIndex:1000, overflowY:"auto", background:bg, color:pri,
fontFamily:ff, fontSize:15, lineHeight:"1.45", padding:"12px 14px 40px"}}>
<div style={{maxWidth:920, margin:"0 auto"}}>
<div style={{...FX, gap:10, paddingBottom:10, borderBottom:"1px solid " + brd}}>
<button ref={topCloseRef} type="button" data-full-close="top" onClick={close}
style={closeBtn}>Close</button>
<span style={{...FXI, fontSize:14, color:mut, fontWeight:600}}><CoTag on={isCo(j)} />
<span>{j.id + " \u00b7 " + j.column}</span></span>
</div>
{CAP_CUT.indexOf(j.id) >= 0 || j.arc ? <div role="note" data-page-cap-job="1"
style={{marginTop:10, padding:"8px 12px", border:"2px solid " + brdStr, borderRadius:radMd,
fontSize:14}}>{(j.arc ? "This paid-and-done job is off the board columns, so this Page keeps "
+ "only its dates, visits, money, hours and costs. " : "Some details for this job are not on "
+ "this Page because the board is too big for one Page. ") + CAP_WHERE}</div> : null}
<div style={{marginTop:14}}>
<h2 id={"full-job-title-" + j.id} style={{fontSize:22, fontWeight:700, margin:0}}>{j.client}</h2>
{diffC ? <div style={{fontSize:14, color:mut, marginTop:2}}>{"Contact: " +
j.clientContact}</div> : null}
<div style={{fontSize:17, fontWeight:600, marginTop:4}}>{j.title}</div>
{j.siteAddress ? <div style={{fontSize:15, color:mut, marginTop:2}}>{j.siteAddress}</div> : null}
{(j.clientPhone || j.clientEmail || j.siteAddress || j.jobFilesUrl) ? (
<div style={{display:"flex", flexWrap:"wrap", gap:8, marginTop:12}}>
{j.clientPhone ? <a href={telHref} onClick={stopA} style={actLink}><span>Call</span>
<span style={{fontSize:12, color:mut, fontWeight:400}}>{j.clientPhone}</span></a> : null}
{j.clientEmail ? <a href={"mailto:" + j.clientEmail} onClick={stopA} style={actLink}>
<span>Email</span><span style={{fontSize:12, color:mut, fontWeight:400}}>{j.clientEmail}</span>
</a> : null}
{j.siteAddress ? <a href={mapHref} target="_blank" rel="noopener noreferrer" onClick={stopA}
style={actLink}>Map</a> : null}
{j.jobFilesUrl ? <a href={j.jobFilesUrl} target="_blank" rel="noopener noreferrer"
onClick={stopA} style={actLink}>Job files</a> : null}</div>) : null}</div>
<div style={{background:j.needsEye.length > 0 ? accSub : sub,
border:"1px solid " + (j.needsEye.length > 0 ? acc : brd), borderRadius:radLg,
padding:"12px 14px", marginTop:14}} data-full-status={j.id}>
<div style={{fontWeight:700, fontSize:16}}>{j.whyHere}</div>
{eyeOut.map((it, idx) => <div key={String(idx)} style={{marginTop:4, fontSize:14}}>{it}</div>)}
{j.stuckReasons && j.stuckReasons.length > 0 ? j.stuckReasons.map((sr, si) => (
<div key={"st-" + String(si)} style={{marginTop:4, fontSize:14}}>{"Stuck: " + sr}</div>)) : null}
<div style={{marginTop:6, fontSize:15}}><strong>Next step: </strong>
{j.nextStep + (j.nextDue ? " (" + j.nextDue + ")" : "")}</div>
{pOut ? <div style={{marginTop:4, fontSize:14, color:mut}}>{pOut}</div> : null}
{j.waitRows.length > 0 ? <div style={{marginTop:8, paddingTop:6, borderTop:"1px solid " + brd}}>
<div style={{fontWeight:600, fontSize:14}}>Waiting on</div>
{j.waitRows.map((w) => <div key={w.id || w.wait} style={{fontSize:14}}>{waitLine(w)}</div>)}
</div> : null}</div>
<div style={{marginTop:14}}>
<div style={{height:6, width:"100%", background:brd, borderRadius:4, overflow:"hidden"}}>
<div style={{height:"100%", width:String(j.pct) + "%", background:acc}} /></div>
<div style={{display:"flex", flexWrap:"wrap", alignItems:"center", gap:"6px 14px", marginTop:6}}>
<button type="button" style={figBtn(fbId === j.bIds.progress)} data-full-fig="progress"
onClick={hitFb(j.bIds.progress)}>{j.progress + " (" + String(j.pct) + "%)"}</button>
{j.overdueDays > 0 && j.bIds.overdue ? <button type="button"
style={figBtn(fbId === j.bIds.overdue)} data-full-fig="overdue" onClick={hitFb(j.bIds.overdue)}>
{String(j.overdueDays) + " days overdue"}</button> : null}
{j.stageStuck && j.bIds.stage_days && j.daysInStage !== null && j.daysInStage !== undefined ? (
<button type="button" style={figBtn(fbId === j.bIds.stage_days)} data-full-fig="stage-days"
onClick={hitFb(j.bIds.stage_days)}>
{String(j.daysInStage) + (j.daysInStage === 1 ? " day in " : " days in ") + j.column}
</button>) : null}
{j.chaseBadges ? j.chaseBadges.map((cb) => <Status key={cb} tone="warning">{cb}</Status>)
: null}</div>
{DATA.hasVisitsSchema && j.visits && j.visits.length > 0 ? (
<div style={{marginTop:6, fontSize:14, color:mut}}>{j.visits.map((v) => (
<div key={v.id || v.start} style={(v.clash || v.offDay) ? {color:"#b71c1c", fontWeight:600}
: undefined}>
{v.purpose + ": " + v.start + (v.end ? " to " + v.end : "") + vCr(v)
+ (v.offDay ? " - Booked " + v.offDay : "")
+ (v.clash ? " - Visit clash (" + (v.clashWith || "overlaps another visit") + ")" : "")}</div>
))}</div>) : null}
{(j.start || j.finish || j.finishedOn
|| !(DATA.hasVisitsSchema && j.visits && j.visits.length > 0))
? (<div style={{display:"flex", flexWrap:"wrap", gap:"4px 14px", marginTop:4,
fontSize:14, color:mut}}>
{j.start ? <span>{"Start: " + j.start}</span> : null}
{j.finish ? <span>{"Planned finish: " + j.finish}</span> : null}
{j.finishedOn ? <span>{"Finished: " + j.finishedOn}</span> : null}
{(!j.start && !j.finish && !j.finishedOn && !(DATA.hasVisitsSchema && j.visits &&
j.visits.length > 0)) ? <span>No dates scheduled yet.</span> : null}</div>) : null}
{j.openChecks ? <div style={{marginTop:4, fontSize:14, color:mut}}>{"Still to check: " +
j.openChecks}</div> : null}
{j.notNeeded ? <div style={{marginTop:4, fontSize:14, color:mut}}>{"Skipped steps: " +
j.notNeeded}</div> : null}
{fb && progBids.indexOf(fbId) >= 0 ? <BreakdownBox b={fb} close={() => openFb("")} box={bdBox}
mut={mut} brd={brd} acc={acc} /> : null}</div>
<h3 style={secH}>{"Money" + (jMoneyTaxLbl ? " (" + jMoneyTaxLbl + ")" : "")}</h3>
<div style={secCard}><table style={tbl}><tbody>{mRows.map((mr, i) => (<tr key={mr.k}>
<th style={{...thC, ...bt(i)}}>{mr.lbl}</th><td style={{...tdN, ...bt(i)}}>
<button type="button" style={figBtn(fbId === mr.bid)} data-full-fig={mr.k}
onClick={hitFb(mr.bid)}>{mr.val}</button></td></tr>))}</tbody></table>
{j.claimSchedule ? <div style={{padding:"8px 12px", borderTop:"1px solid " + brd, fontSize:14,
color:mut}}>{"Claim schedule: " + j.claimSchedule}</div> : null}</div>
{fb && moneyBids.indexOf(fbId) >= 0 ? <BreakdownBox b={fb} close={() => openFb("")} box={bdBox}
mut={mut} brd={brd} acc={acc} /> : null}
<h3 style={secH}>Quotes</h3>
{j.quotes.length === 0 ? <div style={padM}>No quotes recorded yet.</div>
: j.quotes.map((qx) => { const bl = qx.lines.filter((ln) => !(ln.isVariation && !ln.varAgreed));
return (<div key={qx.id + "-" + qx.version} style={secCard}>
<div style={{padding:"10px 12px", fontWeight:700, background:sub, borderBottom:"1px solid " +
brd}}>
{qHdr(qx)}</div>
{qx.assumptions ? <div style={{padding:"8px 12px", fontSize:14, color:mut,
borderBottom:"1px solid " + brd}}>{"Allowed for: " + qx.assumptions}</div> : null}
{qx.linesMissing ? <div style={{padding:"10px 12px", color:mut}}>Line items still missing.</div>
: bl.length === 0 ? <div style={{padding:"10px 12px", color:mut}}>No agreed quote lines yet.</div>
: (<table style={tbl}><thead><tr>
<th style={{...thC, borderTop:0, ...smM}}>Item</th>
<th style={{...tdN, borderTop:0, ...smM}}>{"Amount" + (exLbl ? " (" + exLbl + ")" : "")}</th>
</tr></thead><tbody>{bl.map((ln, i) => (<tr key={String(i)}><th style={thC}>
<div>{ln.item + (ln.isVariation ? (ln.varHoldNote ? " (" + ln.varHoldNote + ")"
: " (agreed extra)") : "")}</div>
{(ln.qty || ln.rate) ? <div style={smM}>{(ln.qty + " " + ln.unit).trim()
+ (ln.rate ? " @ " + fmtM(ln.rate) : "")}</div> : null}</th>
<td style={tdN}>{ln.total ? fmtM(ln.total) : "-"}</td></tr>))}</tbody></table>)}</div>); })}
{unagreed.length > 0 ? (<div><h3 style={secH}>Unagreed extras</h3><div style={secCard}>
<table style={tbl}><tbody>{unagreed.map((ln, i) => (<tr key={String(i)}>
<th style={{...thC, ...bt(i)}}><div>{ln.item}</div>
<div style={smM}>Not yet agreed - excluded from agreed total</div></th>
<td style={{...tdN, ...bt(i)}}>{ln.total ? fmtM(ln.total) : "-"}</td></tr>))}
</tbody></table></div></div>) : null}
<h3 style={secH}>Invoices</h3>
{j.invoices.length === 0 ? <div style={padM}>No invoices yet.</div> : (<div style={secCard}>
<table style={tbl}><tbody>{j.invoices.map((x, idx) => (
<tr key={x.id + "-" + String(idx)} data-full-invoice={x.id}>
<th style={{...thC, ...bt(idx)}}><div style={{fontWeight:600}}>{x.id
+ (x.label ? " - " + x.label : "") + " (" + x.kind + ")"}</div>
<div style={smM}>{invMeta(x)}</div></th>
<td style={{...tdN, ...bt(idx)}}><div style={{fontWeight:700}}>
{x.badTotal ? (x.badTotalDisplay || "total missing")
: (x.isCredit ? "-" + fmtM(x.total) : fmtM(x.total))}</div>
{x.isCredit ? <div style={smM}>{x.creditFor ? "Credit on " + x.creditFor : "Credit note"}</div>
: (x.badTotal ? <div style={smM}>{(x.paid && toN(x.paid) > 0 ? "Received " + fmtM(x.paid)
+ " \u00b7 " : "") + "Amount unverified"}</div>
: (x.unverified ? <div style={smM}>{x.unvLabel || "unverified"}</div>
: (!x.isDraft && !x.needsReview && x.status !== "cancelled" ? <div style={smM}>
{"Received " + fmtM(x.paid) + (x.credited ? " \u00b7 Credit " + fmtM(x.credited) : "")
+ " \u00b7 Owing " + fmtM(x.owing)}</div> : null)))}</td></tr>))}
</tbody></table></div>)}
<h3 style={secH}>Payments</h3>
{j.payments.length === 0 ? <div style={padM}>No payments recorded yet.</div> : (<div
style={secCard}>
<table style={tbl}><tbody>{j.payments.map((x, idx) => (<tr key={x.id + "-" + String(idx)}>
<th style={{...thC, ...bt(idx)}}><div style={{fontWeight:600}}>{x.id + " on " + x.invoiceId}</div>
<div style={smM}>{[x.receivedOn, x.howKnown, x.notes].filter(Boolean).join(" \u00b7 ")}</div></th>
<td style={{...tdN, ...bt(idx), fontWeight:700}}>{fmtM(x.amount)}</td></tr>))}
</tbody></table></div>)}
<h3 style={secH}>{"Costs" + (!j.labourCost && taxLbl ? " (" + taxLbl + ")" : "")}</h3>
{!hasCosts ? <div style={padM}>{j.costPartial ? "Recorded so far (partial: " +
j.costMissing.join(", ") + ")" : "No costs recorded yet."}</div> : (<div style={secCard}>
<table style={tbl}><tbody>{cRows.map((cr, i) => (<tr key={cr.k}>
<th style={{...thC, ...bt(i)}}><div>{cr.lbl}</div>{cr.sub ? <div style={smM}>{cr.sub}</div> :
null}</th>
<td style={{...tdN, ...bt(i)}}><button type="button" style={figBtn(fbId === cr.bid)}
data-full-fig={cr.k} onClick={hitFb(cr.bid)}>{cr.val}</button></td></tr>))}</tbody></table>
{!j.actualCost && j.costPartial && (j.receiptsCost || j.labourCost) ? (
<div style={{padding:"8px 12px", borderTop:"1px solid " + brd, fontSize:14, color:mut}}>
{"Recorded so far (missing: " + j.costMissing.join(", ") + ")"}</div>) : null}</div>)}
{fb && costBids.indexOf(fbId) >= 0 ? <BreakdownBox b={fb} close={() => openFb("")} box={bdBox}
mut={mut} brd={brd} acc={acc} /> : null}
<div data-slot="job-hours-labour">
{((j.time && j.bIds.hours) || (j.heldTime && j.heldTime.length > 0)) ? (<div>
<h3 style={secH}>{"Time" + (j.time && j.time.sourceLabel ? " (" + j.time.sourceLabel + ")" :
"")}</h3>
<div style={secCard}>{j.time && j.bIds.hours ? (<div>
<div style={{display:"flex", flexWrap:"wrap", gap:"6px 14px", padding:"11px 12px", fontSize:15,
alignItems:"baseline"}}><span><button type="button" style={figBtn(fbId === j.bIds.hours)}
data-full-fig="hrs" onClick={hitFb(j.bIds.hours)}>{j.time.totalLabel}</button>{" all up"}</span>
{j.time.people.map((tp) => <span key={tp.id}>{tp.label + " "}<strong>{tp.hoursLabel}</strong>
</span>)}
{j.labourCost && j.bIds.labour_cost ? <span>{"Labour cost "}
<button type="button" style={figBtn(fbId === j.bIds.labour_cost)} data-full-fig="tlc"
onClick={hitFb(j.bIds.labour_cost)}>{fmtDisp(j.labourCost)}</button></span> : null}</div>
<div data-time-scroll="1" style={{overflowX:"auto", maxWidth:"100%"}}>
<table style={{...tbl, borderCollapse:"separate", borderSpacing:0, minWidth:"max-content"}}>
<thead><tr><th data-time-day="1" style={{...dayTh, ...smM}}>Day</th>
{j.time.people.map((tp) => <th key={tp.id} style={{...tdN, ...smM}}>{tp.label}</th>)}
</tr></thead><tbody>{j.time.days.map((dy) => <tr key={dy.date}>
<th data-time-day="1" style={dayTh}>{dy.label}</th>
{dy.cells.map((cv, ci) => <td key={String(ci)} style={tdN}>{cv}</td>)}</tr>)}
<tr><th data-time-day="1" style={{...dayTh, borderTop:"1.5px solid " + pri,
fontWeight:700}}>Total</th>
{j.time.people.map((tp) => <td key={tp.id} style={{...tdN, borderTop:"1.5px solid " + pri,
fontWeight:700}}>{tp.hoursLabel}</td>)}</tr></tbody></table></div>
{j.time.notes.map((nt, ni) => <div key={String(ni)} style={{padding:"8px 12px",
borderTop:"1px solid " + brd, ...smM}}>{nt}</div>)}</div>) : null}
{j.heldTime && j.heldTime.length > 0 ? <div data-job-held-time={j.id}
style={{borderTop:j.time ? "1px solid " + brd : 0}}>
<div style={{padding:"8px 12px 2px", fontSize:13, fontWeight:700}}>Needs you</div>
<HeldBox rows={j.heldTime} mut={mut} brd={brd} acc={acc} /></div> : null}
<div data-time-example="1" style={{padding:"8px 12px", borderTop:"1px solid " + brd, ...smM}}>
{'Wrong? Tell me in chat, e.g. "' + tEx + '".'}</div></div>
{fb && fbId === j.bIds.hours ? <BreakdownBox b={fb} close={() => openFb("")} box={bdBox}
mut={mut} brd={brd} acc={acc} /> : null}</div>) : null}</div>
<div data-slot="job-profit">
{jp && j.bIds.profit ? (<div>
<h3 style={secH}>{jp.heading}</h3>
<div style={secCard}><table style={tbl}><tbody>
<tr><th style={{...thC, borderTop:0}}>Job income</th>
<td style={{...tdN, borderTop:0}}><button type="button" data-full-fig="prof-inc"
style={figBtn(fbId === j.bIds.profit_income)}
onClick={hitFb(j.bIds.profit_income)}>{fmtDisp(jp.revenue)}</button></td></tr>
<tr><th style={thC}>Receipts</th><td style={tdN}><button type="button" data-full-fig="prof-rec"
style={figBtn(fbId === j.bIds.profit_receipts)} onClick={hitFb(j.bIds.profit_receipts)}>
{fmtDisp(jp.receipts)}</button></td></tr>
<tr><th style={thC}>Labour</th><td style={tdN}><button type="button" data-full-fig="prof-lab"
style={figBtn(fbId === j.bIds.profit_labour)}
onClick={hitFb(j.bIds.profit_labour)}>{fmtDisp(jp.labour)}</button></td></tr>
<tr><th style={{...thC, fontWeight:700, borderTop:"1.5px solid " + pri}}>{jp.label}</th>
<td style={{...tdN, borderTop:"1.5px solid " + pri}}>
<button type="button" style={figBtn(fbId === j.bIds.profit)} data-full-fig="prof"
onClick={hitFb(j.bIds.profit)}>{fmtDisp(jp.profit)}</button>
{jp.marginPct !== null ? <span style={{marginLeft:6, ...smM}}>{String(jp.marginPct) +
"%"}</span> : null}
</td></tr></tbody></table>
{jp.notes.map((pn, pi) => <div key={String(pi)} style={{padding:"8px 12px",
borderTop:"1px solid " + brd, ...smM}}>{pn}</div>)}</div>
{fb && profBids.indexOf(fbId) >= 0 ? <BreakdownBox b={fb} close={() => openFb("")} box={bdBox}
mut={mut} brd={brd} acc={acc} /> : null}</div>) : null}</div>
<h3 style={secH}>Notes</h3>
<div style={{...secCard, padding:"12px 14px"}}>{j.notes ? j.notes : <span
style={{color:mut}}>No notes yet.</span>}</div>
{j.crewNote ? (<div data-full-crew-note={j.id}><h3 style={secH}>Crew note (owner-only)</h3>
<div style={{...secCard, padding:"12px 14px"}}>{j.crewNote}</div></div>) : null}
<h3 style={secH}>Job files</h3>
<div style={{...secCard, padding:"12px 14px"}}>{j.jobFilesUrl ? (
<a href={j.jobFilesUrl} target="_blank" rel="noopener noreferrer" onClick={stopA}
style={{color:acc, textDecoration:"underline", fontWeight:600}}>Job files</a>)
: <span style={{color:mut}}>No job files link stored yet.</span>}</div>
{j.homeAppUrl || j.homeAppText ? (<div style={{marginTop:18}}>{j.homeAppUrl ? (<div>
<a href={j.homeAppUrl} target="_blank" rel="noopener noreferrer" onClick={stopA}
data-full-home-link={j.id} style={{display:"inline-flex", alignItems:"center", minHeight:44,
padding:"0 16px", borderRadius:radMd, border:"1px solid " + acc, background:accSub, color:acc,
textDecoration:"none", fontWeight:600, fontSize:15}}>{j.homeAppLinkLabel}</a>
{j.homeAppText ? <div data-full-home-ref={j.id} style={{fontSize:13, color:mut,
marginTop:4}}>{j.homeAppText}</div> : null}</div>) : (<div data-full-home-ref={j.id}
style={{padding:"10px 14px", borderRadius:radMd, border:"1px solid " + brd, background:sub,
color:mut, fontSize:14}}>{j.homeAppText}</div>)}</div>) : null}
<div style={{marginTop:20, paddingTop:12, borderTop:"1px solid " + brd, display:"flex",
justifyContent:"flex-end"}}><button type="button" data-full-close="bottom" onClick={close}
style={{...closeBtn, width:"100%"}}>Close</button></div></div></div>); };
//@end

// v4.42-tabs: tabs and sub-tabs are client-side state only. A tab list row (TR) opens the full job
// view; its figure opens the job's own breakdown; every group figure opens a breakdown built from
// the same rows, so it always adds up.
type TR = { k: string; jid?: string; ti: string;
de?: string; am?: string; mo?: string; bid?: string;
bad?: string; dt?: string; ln?: TR[]; n?: number; co?: boolean };
type UI = { tb: string; tog: (id: string) => void;
go: (jid: string, el: HTMLButtonElement) => void;
mut: string; brd: string; acc: string; accSub: string; elev: string; pri: string; ff: string;
rad: number; numBtn: (act: boolean) => CSSProperties; box: CSSProperties };
const MONS = "JanFebMarAprMayJunJulAugSepOctNovDec", WDAYS = "SunMonTueWedThuFriSat";
const WIN_DAYS = 30, WIN_MAX = 15;
// Breakdowns the Page makes itself (jobs off the columns, month roll-ups); DATA stays as packed.
const XB: Record<string, Breakdown> = {};
const p2 = (n: number) => (n < 10 ? "0" : "") + String(n);
const isoD = (s?: string): string => { if (!s) return "";
let m = /([0-9]{4})-([0-9]{2})-([0-9]{2})/.exec(s); if (m) return m[0];
m = /([0-9]{1,2}) ([A-Z][a-z][a-z]) ([0-9]{4})/.exec(s);
const i = m ? MONS.indexOf(m[2]) : -1;
return m && i >= 0 && i % 3 === 0 ? m[3] + "-" + p2(i / 3 + 1) + "-" + p2(Number(m[1])) : ""; };
const dObj = (d: string) => new Date(Date.UTC(Number(d.slice(0, 4)), Number(d.slice(5, 7)) - 1,
Number(d.slice(8, 10))));
const addD = (d: string, n: number) => { const x = dObj(d); x.setUTCDate(x.getUTCDate() + n);
return x.toISOString().slice(0, 10); };
const dLbl = (d: string) => { const x = dObj(d), w = x.getUTCDay() * 3, mo = x.getUTCMonth() * 3;
return WDAYS.slice(w, w + 3) + " " + String(x.getUTCDate()) + " " + MONS.slice(mo, mo + 3); };
const byDt = (a: TR, b: TR) => (a.dt || "").localeCompare(b.dt || "");
const tWhere = () => "the full text board (board-" + DATA.asOf
+ ".txt) and the board data file (board-"
+ DATA.asOf + ".json)";
// History (paid, accepted, credited) shows the last WIN_DAYS days, WIN_MAX at most, newest first;
// the rest is one line. Callers never pass money that is owing, overdue or waiting. Undated items
// (no sent, received or due date yet, e.g. a new credit note) count as recent: listed first and
// never rolled into the older line.
const vCr = (v: V) => (v.crew ? " \u00b7 " + v.crew : v.crew === "" ? " \u00b7 No crew yet" : "")
+ (v.van ? " \u00b7 van " + v.van : "") + (v.xn ? " \u00b7 " + v.xn : "");
function winRows(rs: TR[], ad: string): [TR[], TR[]] {
const s = rs.slice().sort((a, b) => (b.dt || "9").localeCompare(a.dt || "9"));
const cut = ad ? addD(ad, -WIN_DAYS) : "", keep = s.filter((r, i) => !ad || !r.dt
|| r.dt >= cut && i < WIN_MAX);
return [keep, s.filter((r) => keep.indexOf(r) < 0)]; }
// A row's own lines (zero lines after the first dropped); one more line makes them add up to the
// row figure.
const lnB = (rs: TR[], tot: string, lbl: string) => { let c = Math.round(toN(tot) * 100);
rs = rs.filter((r, n) => !n || toN(r.mo || ""));
rs.forEach((r) => { c -= Math.round(toN(r.mo || "") * 100); });
return c ? rs.concat({ k: "z", ti: rs.length ? lbl : "Total", mo: (c / 100).toFixed(2) }) : rs; };
// A row stands for r.n items when it is a month roll-up (else 1).
const nOf = (rs: TR[]) => rs.reduce((s, r) => s + (r.n || 1), 0);
function grpB(id: string, title: string, rs: TR[]): Breakdown {
let c = 0; const money = rs.some((r) => !!r.mo), q = nOf(rs);
rs.forEach((r) => { c += Math.round(toN(r.mo || "0") * 100); });
const tot = (c / 100).toFixed(2), n = String(q) + (q === 1 ? " item" : " items");
return { id, ref: 0, kind: money ? "money" : "count", title, figure: money ? fmtM(tot) : n,
expected: money ? fmtM(tot) : n, window: "As of " + DATA.refreshedAt,
rows: rs.map((r) => ({ id: r.k, label: r.ti, detail: r.de, amount: r.mo,
co: r.co || !!(r.jid && CO_S.m[r.jid]) })), extra: [],
totalLabel: "Total: " + n + (money ? ", " + fmtM(tot) : ""), moneyTotal: tot, note: "" }; }

//@late
K.Grp =
function Grp(p: { id: string; h: string; rows: TR[]; old?: TR[]; u: UI; what?: string }) {
const { id, h, rows, u } = p, old = p.old || [], all = rows.concat(old);
const b = grpB(id, h, all), ob = grpB(id + ":older", h + " (older)", old);
const fig = (k: string, lbl: string) => (<button type="button" data-tab-fig={k}
style={{...u.numBtn(u.tb === k), fontSize:13, minHeight:32}}
onClick={() => u.tog(k)}>{lbl}</button>);
const bx = (x?: Breakdown) => x ? <div style={{padding:"0 8px 8px"}}><BreakdownBox b={x}
close={() => u.tog("")} box={u.box} mut={u.mut} brd={u.brd} acc={u.acc} /></div> : null;
const cell: CSSProperties = { ...NO_BTN, flex:1, minWidth:0, minHeight:40, display:"flex",
flexDirection:"column", justifyContent:"center", textAlign:"left", color:u.pri, fontFamily:u.ff,
fontSize:14, padding:"4px 0", cursor:"default" };
const row = (r: TR, i: number) => { const rk = "r:" + r.k, bd = r.ln ? grpB(rk, r.ti, r.ln) : r.bid
? DATA.breakdowns[r.bid] || XB[r.bid] : undefined;
return (<div key={r.k} data-tab-line={r.k} data-tab-n={r.n || 1}
style={{borderTop:i ? "1px solid " + u.brd : 0}}>
<div style={{display:"flex", alignItems:"center", gap:8, padding:"2px 12px"}}>
<button type="button" data-tab-job={r.jid} disabled={!r.jid} style={{...cell,
cursor:r.jid ? "pointer" : "default"}} onClick={(ev: MouseEvent<HTMLButtonElement>) =>
u.go(r.jid || "", ev.currentTarget)}><span style={{...FXI, fontWeight:600}}><span>{r.ti}</span>
<CoTag on={r.co || !!(r.jid && CO_S.m[r.jid])} /></span>
{r.de ? <span style={{fontSize:12, color:u.mut, marginTop:1}}>{r.de}</span> : null}</button>
{r.bad ? <Status tone="danger">{r.bad}</Status> : null}
{r.am ? (bd ? fig(rk, r.am) : <span style={{fontWeight:600, fontSize:13}}>{r.am}</span>)
: null}</div>
{u.tb === rk ? bx(bd) : null}</div>); };
// The older line opens the older items as rows (each figure opens its own lines) and their total.
const oOpen = u.tb === ob.id || old.some((r) => u.tb === "r:" + r.k);
return (<div data-tab-group={id} style={{marginTop:14}}>
<div style={{...FX, gap:8}}><b style={{fontSize:15}}>{h}</b>{fig(id, b.figure)}</div>
{u.tb === id ? bx(b) : null}
<div style={{background:u.elev, border:"1px solid " + u.brd, borderRadius:u.rad, marginTop:6,
overflow:"hidden"}}>
{all.length ? null : <div style={{padding:"10px 12px", color:u.mut, fontSize:13}}>
None right now.</div>}
{rows.map(row)}
{old.length ? (<div data-tab-older={id} style={{borderTop:rows.length ? "1px solid " + u.brd
: 0, padding:"8px 12px", fontSize:13, color:u.mut}}>
{fig(ob.id, "+ " + String(nOf(old)) + " older " + (p.what || "items")
.replace(nOf(old) === 1 ? /s$/ : /$^/, "") + (ob.kind === "money" ? " (" + ob.figure + ")" : ""))}
{" not listed here: this list shows the last " + String(WIN_DAYS) + " days, "
+ String(WIN_MAX) + " at most, newest first. They are in " + tWhere() + "."}</div>) : null}</div>
{oOpen ? <div style={{padding:"0 8px 8px"}}><div style={u.box} data-breakdown-id={ob.id}>
<div style={{fontWeight:600, color:u.acc}}>{ob.title + ": " + ob.figure}</div>{old.map(row)}
<div style={{fontWeight:600, fontSize:12, borderTop:"1px solid " + u.brd, paddingTop:4}}>
{ob.totalLabel}</div></div></div> : null}</div>); };
K.payMon =
function payMon(p: { rs: TR[] }): TR[] {
// Finance > Paid: each month's payments as one line that opens its list (all of them add up).
const by: Record<string, TR[]> = {};
p.rs.forEach((r) => { const m = (r.dt || "").slice(0, 7) || "no date";
(by[m] = by[m] || []).push(r); });
return Object.keys(by).sort().reverse().map((m) => { const rs = by[m];
let c = 0; rs.forEach((r) => { c += Math.round(toN(r.mo || "") * 100); });
const tot = (c / 100).toFixed(2), i = Number(m.slice(5, 7)), q = nOf(rs);
return { k: "m" + m, ti: i ? MONS.slice(i * 3 - 3, i * 3) + " " + m.slice(0, 4) : m,
de: String(q) + (q === 1 ? " payment" : " payments"), am: fmtM(tot), mo: tot,
dt: m, ln: rs.slice().sort(byDt).map((r) => ({ k: r.k, jid: r.jid, ti: r.ti, de: r.de, mo: r.mo,
n: r.n, co: r.co || !!(r.jid && CO_S.m[r.jid]) })) };
}); };
K.CalView =
function CalView(p: { u: UI; month: boolean; off: number; setOff: (n: number) => void; day: string;
setDay: (d: string) => void; ad: string; items: TR[]; wide: boolean }) {
const { u, month, off, setOff, day, setDay, ad, items, wide } = p;
const at: Record<string, TR[]> = {};
items.forEach((r) => { const d = r.dt || ""; (at[d] = at[d] || []).push(r); });
const mon = (d: string) => addD(d, -((dObj(d).getUTCDay() + 6) % 7));
const m0 = dObj(ad.slice(0, 8) + "01"); m0.setUTCMonth(m0.getUTCMonth() + off);
const first = m0.toISOString().slice(0, 10), ym = first.slice(0, 7);
const start = month ? mon(first) : addD(mon(ad), 7 * off);
const days: string[] = [];
for (let i = 0; i < (month ? 42 : 7); i++) days.push(addD(start, i));
const title = month ? MONS.slice(m0.getUTCMonth() * 3, m0.getUTCMonth() * 3 + 3) + " "
+ first.slice(0, 4) : dLbl(days[0]) + " - " + dLbl(days[6]) + " " + days[6].slice(0, 4);
const nav: CSSProperties = { minHeight:40, padding:"6px 12px", borderRadius:8,
border:"1px solid " + u.brd, background:u.elev, color:u.pri, fontFamily:u.ff, fontSize:14,
cursor:"pointer" };
const sel = day || ad;
const head = (<div style={{...FX, gap:8, flexWrap:"wrap", marginTop:12}}>
<div data-cal-title="1" style={{fontWeight:700, fontSize:16}}>{title}</div>
<div style={{display:"flex", gap:6}}>
<button type="button" data-cal-nav="prev" style={nav} onClick={() => setOff(off - 1)}>
{"< Previous"}</button>
<button type="button" data-cal-nav="now" style={nav} onClick={() => setOff(0)}>
{month ? "This month" : "This week"}</button>
<button type="button" data-cal-nav="next" style={nav} onClick={() => setOff(off + 1)}>
{"Next >"}</button></div></div>);
// A rolled-up line (r.ln) opens its own lines; any other line opens its job.
const item = (r: TR) => (<div key={r.k}><button type="button" data-tab-job={r.jid}
data-cal-roll={r.ln && r.k} onClick={(ev: MouseEvent<HTMLButtonElement>) => r.ln
? u.tog("r:" + r.k) : u.go(r.jid || "", ev.currentTarget)}
style={{...NO_BTN, display:"block", width:"100%", textAlign:"left", minHeight:40,
padding:"5px 0", borderTop:"1px solid " + u.brd, color:u.pri, fontFamily:u.ff, fontSize:13}}>
<div style={{...FXI, fontWeight:600, color:r.bad ? "#a3211b" : u.pri}}><span>{r.ti}</span>
<CoTag on={r.co || !!(r.jid && CO_S.m[r.jid])} /></div>
<div style={{fontSize:12, color:u.mut}}>{r.de}</div></button>
{r.ln && u.tb === "r:" + r.k ? <BreakdownBox {...u} b={grpB("r:" + r.k, r.ti, r.ln)}
close={() => u.tog("")} /> : null}</div>);
if (!month) return (<div>{head}
<div style={{display:"grid", gridTemplateColumns:wide ? "repeat(7, minmax(0, 1fr))" : "1fr",
gap:6, marginTop:8}}>{days.map((d) => (<div key={d} data-cal-day={d} style={{background:u.elev,
border:(d === ad ? "2px solid " + u.acc : "1px solid " + u.brd), borderRadius:u.rad,
padding:"6px 8px", minWidth:0}}>
<div style={{fontWeight:700, fontSize:13, color:d === ad ? u.acc : u.pri, paddingBottom:4}}>
{dLbl(d) + (d === ad ? " (today)" : "")}</div>
{(at[d] || []).map(item)}
{(at[d] || []).length === 0 ? <div style={{fontSize:12, color:u.mut}}>Nothing on.</div> : null}
</div>))}</div></div>);
const list = at[sel] || [];
return (<div>{head}
<div style={{display:"grid", gridTemplateColumns:"repeat(7, minmax(0, 1fr))", gap:4,
marginTop:8}}>{[1, 2, 3, 4, 5, 6, 0].map((w) => (<div key={"h" + w} style={{fontSize:12,
color:u.mut, textAlign:"center"}}>{WDAYS.slice(w * 3, w * 3 + 3)}</div>))}
{days.map((d) => { const rs = at[d] || [], n = nOf(rs), hd = nOf(rs.slice(3)),
inM = d.slice(0, 7) === ym, on = d === sel;
return (<button key={d} type="button" data-cal-day={d} data-cal-count={n} aria-pressed={on}
onClick={() => setDay(d)} style={{minHeight:wide ? 84 : 48, minWidth:0, padding:4,
borderRadius:6, cursor:"pointer", textAlign:"left", verticalAlign:"top", display:"flex",
flexDirection:"column", alignItems:"stretch", justifyContent:"flex-start", overflow:"hidden",
fontFamily:u.ff, color:inM ? u.pri : u.mut, background:on ? u.accSub : u.elev,
border:on ? "2px solid " + u.acc : (d === ad ? "2px solid " + u.brd : "1px solid " + u.brd)}}>
<span style={{fontSize:13, fontWeight:d === ad ? 700 : 500}}>{String(dObj(d).getUTCDate())}</span>
{wide ? rs.slice(0, 3).map((r) => <span key={r.k} style={{fontSize:11, display:"flex",
alignItems:"center", gap:3, minWidth:0, whiteSpace:"nowrap", overflow:"hidden",
textOverflow:"ellipsis", color:u.pri}}>{(r.co || !!(r.jid && CO_S.m[r.jid]))
? <CoTag on={true} sm={true} /> : null}{r.ti + ": " + r.de}</span>)
: null}
{(wide ? hd : n) > 0 ? <span style={{fontSize:11,
fontWeight:700, color:u.acc}}>{wide ? "+" + String(hd) + " more" : String(n)}</span> : null}
</button>); })}</div>
<div data-cal-list={sel} style={{marginTop:10, background:u.elev, border:"1px solid " + u.brd,
borderRadius:u.rad, padding:"6px 12px"}}>
<div style={{fontWeight:700, fontSize:14, paddingBottom:4}}>
{dLbl(sel) + " " + sel.slice(0, 4)}</div>
{list.map(item)}
{list.length === 0 ? <div style={{fontSize:13, color:u.mut, padding:"4px 0"}}>Nothing on this day.
</div> : null}</div></div>); };
//@end

//@late gapb
K.arcJobs =
function arcJobs(p: { a: (unknown[] | Roll)[] }): Job[] {
// Gap fix B / G17: a paid-and-done job off the board columns, from its light record (DATA.arc).
// Every figure in its full view opens a breakdown made here from the same record: it adds up.
if (ARCM.a === p.a) return ARCM.j;
const S = (x: unknown) => (x === undefined || x === null ? "" : String(x));
const js = p.a.filter((x) => Array.isArray(x)).map((x) => { const a = x as any[];
const c = a[12] as any[], pf = a[13] as any[], m = a[14] as any[], t = a[11] as any[];
const ns = a[15] as any[];
const j: Job = { id:S(a[0]), title:S(a[2]), shortTitle:S(a[2]), client:S(a[1]), clientPhone:"",
clientEmail:"", clientContact:"", siteAddress:"", homeApp:"", homeAppRef:"", homeAppText:"",
homeAppUrl:"", homeAppLinkLabel:"", cardType:"", jobType:"", lane:S(a[3]), column:S(a[4]),
sheetColumn:S(a[4]), start:S(a[5]), finish:S(a[16]), finishedOn:S(a[6]), claimSchedule:"",
stillToBill:S(c[8]), progressClaimPaid:false, depositPaid:false, unbilledChip:"",
costPartial:!!c[5], costMissing:c[6] as string[], progress:S(ns[1]) || "Paid and done",
progressShort:"Paid and done", progressN:1, progressM:1, pct:100, done:true, paid:true,
moneyChip:"", hasDraftInvoice:false, faceFlags:[], paidMark:"", progressNote:"", overdueDays:0,
dateTag:"", whyHere:"Paid and done", needsEye:[], nextStep:S(ns[0]), nextDue:"", nextDueShort:"",
waits:[], waitRows:[], blocked:false, stuck:false, thisWeek:false,
notes:"Not kept on this Page for a job off the board columns (see the note at the top).",
notNeeded:"", openChecks:"", quoted:S(c[7]), estCost:S(c[3]), receiptsCost:S(c[2]),
labourCost:S(c[0]), labourSource:"", labourSourceLabel:S(c[1]), actualCost:S(c[4]), created:"",
updated:"", status:"active", jobFilesUrl:"", arc:true, bIds:{},
money:{ invoiced:S(m[0]), paid:S(m[1]), owing:S(m[2]), credited:S(m[3]) },
quotes:(a[8] as any[][]).map((q) => ({ id:S(q[0]), version:S(q[1]), status:S(q[2]),
total:S(q[3]), sentOn:S(q[4]), validUntil:S(q[5]), isAccepted:!!q[6], score:"", band:"",
assumptions:"", lines:[] })),
invoices:(a[9] as any[][]).map((x) => ({ id:S(x[0]), label:S(x[1]), kind:S(x[2]),
status:S(x[3]), statusLabel:S(x[4]) || S(x[3]), total:S(x[5]), paid:S(x[6]), credited:S(x[7]),
owing:S(x[8]), due:S(x[9]), sentOn:S(x[10]), taxLabel:S(x[11]), creditFor:S(x[12]),
isCredit:!!x[13], isDraft:/d/.test(S(x[14])), badTotal:/b/.test(S(x[14])),
needsReview:/r/.test(S(x[14])), unverified:/u/.test(S(x[14])), chase:S(x[15]) || undefined,
reason:"", sentHow:"" })),
payments:(a[10] as any[][]).map((x) => ({ id:S(x[0]), invoiceId:S(x[1]), amount:S(x[2]),
receivedOn:S(x[3]), howKnown:S(x[4]), notes:"" })),
visits:(a[7] as any[][]).map((v, i) => ({ id:S(a[0]) + "." + String(i), purpose:S(v[0]),
start:S(v[1]), end:/[0-9]{4}/.test(S(v[2])) || !S(v[2]) ? S(v[2])
: S(v[1]).replace(/ [^ ]+$/, " ") + S(v[2]),
crew:v.length > 3 && v[3] !== null ? S(v[3]) : undefined, van:v[4] ? S(v[4]) : undefined,
xn:S(v[5]) || undefined })) };
if (t) j.time = { totalLabel:S(t[0]), sourceLabel:S(t[2]), ownerHours:"", unpricedCrewHours:"",
profitPartial:false, beforeOwnTime:false, lumpOverlap:false, days:[], notes:[],
people:(t[1] as any[][]).map((x, i) => ({ id:"a" + String(i), label:S(x[0]), role:"crew",
hoursLabel:S(x[1]) })) };
if (pf) j.profit = { revenue:S(pf[4]), receipts:S(pf[5]), labour:S(pf[6]), directCost:"",
profit:S(pf[0]), marginPct:pf[2] === "" || pf[2] === null ? null : Number(pf[2]), partial:false,
partialReasons:[], beforeOwnTime:false, ownerHours:"", label:S(pf[1]), heading:S(pf[3]),
taxBasis:"", notes:[], incL:pf[7] };
arcBds(j);
return j; });
ARCM.a = p.a; ARCM.j = js;
return js; };
const ARCM: { a?: unknown; j: Job[] } = { j: [] };
// The breakdowns of a job off the columns, from its light record: money lines add up to the figure
// (a last "Other differences" line if the record does not hold every part).
const arcBds = (j: Job) => {
const who = " (" + j.client + ")", iv = j.invoices.filter((x) => !x.isCredit);
const cr = j.invoices.filter((x) => x.isCredit), more = "Each line is in " + tWhere() + ".";
const put = (k: string, b: Breakdown) => { b.id = "a:" + j.id + ":" + k; XB[b.id] = b;
j.bIds[k] = b.id; };
const mb = (k: string, w: string, fig: string, rs: TR[], nt?: string) => { if (!fig) return;
const b = grpB("", j.id + " " + w + who, lnB(rs, fig, "Other differences"));
b.figure = fmtM(fig); b.totalLabel = "Total " + w + ": " + fmtM(fig); b.note = nt || "";
put(k, b); };
const ivL = (f: (x: I) => string) => iv.map((x) => ({ k: x.id, ti: x.id + " (" + x.kind + ", "
+ x.statusLabel + ")", de: x.due ? "Due " + x.due : x.sentOn, mo: f(x) }));
mb("invoiced", "sent invoiced", j.money.invoiced, ivL((x) => x.total));
mb("paid", "received", j.money.paid, j.payments.map((x) => ({ k: x.id, ti: x.id + " on "
+ x.invoiceId, de: [x.receivedOn, x.howKnown].filter(Boolean).join(" \u00b7 "), mo: x.amount })));
const cd = j.money.credited || "";
if (toN(cd)) mb("credits", "credits", cd, cr.map((x) => ({ k: x.id,
ti: x.id + (x.creditFor ? " on " + x.creditFor : ""), de: x.sentOn, mo: x.total })));
mb("owing", "sent owing", j.money.owing, ivL((x) => x.owing));
mb("quoted", "quoted", j.quoted, j.quotes.filter((q) => q.isAccepted).map((q) => ({ k: q.id,
ti: "Quote " + q.id + " v" + q.version + " (accepted)", mo: q.total })));
mb("still_to_bill", "still to bill", j.stillToBill, [{ k: "s", ti: "Still to bill",
mo: j.stillToBill }], more);
mb("est_cost", "estimated cost", j.estCost, [{ k: "e", ti: "Estimated cost", mo: j.estCost }]);
mb("receipts_cost", "receipts cost", j.receiptsCost, [{ k: "r", ti: "Receipts on this job",
mo: j.receiptsCost }], more);
mb("labour_cost", "labour cost", j.labourCost, [{ k: "l", ti: "Labour",
de: j.labourSourceLabel, mo: j.labourCost }], more);
mb("actual_cost", "actual cost", j.actualCost, [{ k: "r", ti: "Receipts", mo: j.receiptsCost },
{ k: "l", ti: "Labour", de: j.labourSourceLabel, mo: j.labourCost }].filter((x) => !!x.mo));
const jp = j.profit;
if (jp) { const inc = jp.incL ? jp.incL.map((x, i) => ({ k: "i" + String(i), ti: x[0], de: x[1],
mo: x[2] })) : iv.map((x) => ({ k: x.id, ti: "Invoice " + x.id, de: x.sentOn,
mo: x.total })).concat(cr.map((x) => ({ k: x.id, ti: "Credit note " + x.id, de: x.sentOn,
mo: "-" + x.total })));
mb("profit_income", "job income", jp.revenue, inc, jp.heading);
mb("profit_receipts", "receipts", jp.receipts, [{ k: "r", ti: "Receipts", mo: jp.receipts }],
more);
mb("profit_labour", "labour", jp.labour, [{ k: "l", ti: "Labour", de: j.labourSourceLabel,
mo: jp.labour }], more);
mb("profit", "profit", jp.profit, [{ k: "i", ti: "Job income", mo: jp.revenue },
{ k: "r", ti: "Receipts", mo: "-" + jp.receipts }, { k: "l", ti: "Labour", mo: "-" + jp.labour }],
jp.heading); }
const tm = j.time;
if (tm) put("hours", { id: "", kind: "hours", title: j.id + " hours" + who, figure: tm.totalLabel,
window: "As of " + DATA.refreshedAt, rows: tm.people.map((x) => ({ id: x.id, label: x.label,
hours: String(parseFloat(x.hoursLabel) || 0) })), extra: [], note: more,
totalLabel: "Total: " + tm.totalLabel, moneyTotal: "" });
put("progress", { id: "", kind: "progress", title: j.id + " progress" + who,
figure: "Paid and done", window: "As of " + DATA.refreshedAt, rows: [{ label: j.progress,
detail: "Finished " + (j.finishedOn || j.finish) + " \u00b7 received " + fmtM(j.money.paid) }],
extra: [], note: "", totalLabel: "Paid and done (100%)", moneyTotal: "" }); };
K.yrRows =
function yrRows(p: { arc: Job[] }): Record<string, TR[]> {
// Gap fix B: rows for lost & cancelled jobs (G01), month roll-ups the size guard made (G17) and
// the paid-and-done jobs off the board columns, by finishing month (Other > Records).
const L = DATA.lostJobs || [];
const R = (DATA.arc || []).filter((x) => !Array.isArray(x)) as Roll[];
const o: Record<string, TR[]> = {};
"xl xp xc xil xq xk xo".split(" ").forEach((k) => { o[k] = []; });
const mL = (m: string) => /^[0-9]{4}-[0-9]{2}$/.test(m) ? MONS.slice(Number(m.slice(5)) * 3 - 3,
Number(m.slice(5)) * 3) + " " + m.slice(0, 4) : "no date";
const mEnd = (m: string) => { if (!/^[0-9]{4}-[0-9]{2}$/.test(m)) return "";
const d = dObj(m + "-01"); d.setUTCMonth(d.getUTCMonth() + 1); d.setUTCDate(0);
return d.toISOString().slice(0, 10); };
L.forEach((x) => { const n = x.client + " - " + x.shortTitle, lj = " (lost job " + x.id + ")";
const lco = isCo(x);
const pl: TR[] = x.payments.map((y, k) => ({ k: "p" + String(k), ti: "Pay " + y.id + " on "
+ y.invoiceId, de: y.receivedOn, mo: y.amount }));
o.xl.push({ k: "L" + x.id, ti: n, de: "Lost " + x.lostOn + " \u00b7 was in " + x.column
+ " \u00b7 " + x.reason + " \u00b7 Money: " + x.moneyLine, dt: isoD(x.lostOn), co: lco,
am: pl.length ? fmtM(x.money.net) : "", mo: pl.length ? x.money.net : undefined,
ln: pl.length ? lnB(pl, x.money.net, "Other differences") : undefined });
x.payments.forEach((y, k) => o.xp.push({ k: "Lp" + x.id + "." + String(k), ti: n + lj,
de: y.id + " on " + y.invoiceId + " \u00b7 " + y.receivedOn, am: fmtM(y.amount), mo: y.amount,
co: lco, ln: [{ k: "p", ti: y.id + " on " + y.invoiceId, de: y.receivedOn, mo: y.amount }],
dt: isoD(y.receivedOn) }));
x.invoices.forEach((y, k) => { const v = (y.isCredit ? "-" : "") + y.total;
(y.isCredit ? o.xc : o.xil).push({ k: "Li" + x.id + "." + String(k), ti: y.id + " \u00b7 "
+ n + lj, de: (y.isCredit ? "credit" + (y.creditFor ? " on " + y.creditFor : "") : y.kind)
+ " \u00b7 " + y.status + (y.sentOn ? " \u00b7 sent " + y.sentOn : "")
+ (y.isCredit ? "" : " \u00b7 paid " + fmtM(y.paid) + " \u00b7 owing " + fmtM(y.owing)),
am: fmtM(v), mo: v, co: lco,
ln: [{ k: "t", ti: y.id + " " + (y.isCredit ? "credit" : y.kind) + " total", mo: v }],
dt: isoD(y.sentOn) }); });
x.quotes.forEach((q, k) => o.xq.push({ k: "Lq" + x.id + "." + String(k), ti: n + lj,
de: "Quote " + q.id + " v" + q.version + " (" + q.status + (q.sentOn ? ", sent " + q.sentOn : "")
+ ") \u00b7 " + x.reason, am: fmtM(q.total), mo: q.total, co: lco,
ln: [{ k: "t", ti: "Quote " + q.id + " total", mo: q.total }], dt: isoD(q.sentOn) }));
o.xk.push({ k: "Lc" + x.id, ti: "Lost: " + x.reason, de: n, dt: isoD(x.lostOn), co: lco });
(x.visits || []).forEach((v, k) => {
const h = (s?: string) => (/[0-9]{4} (.+)$/.exec(s || "") || [])[1];
o.xk.push({ k: "Lv" + x.id + "." + String(k), ti: v.purpose + (h(v.start) ? " " + h(v.start)
+ (h(v.end) ? "-" + h(v.end) : "") : "") + vCr(v) + " (lost job)", de: n, dt: isoD(v.start),
co: lco }); });
});
// Month roll-ups (fix 5): one generic loop over DATA.rg. Each group's rolled lines go to
// o["R" + id]; the Page's G / GW add them to the group with that id. A line opens its own
// lines, which add up.
R.forEach((r) => { const w = "Paid-and-done jobs finished in " + mL(r.m) + " (rolled up)";
Object.keys(r.g).forEach((g) => { const [s1, s2, un, on] = (DATA.rg || {})[g] || ["item", "items",
"", ""], wd = (c: number) => String(c) + " " + (c === 1 ? s1 : s2),
mon = (b: string) => b.length === 7;
r.g[g].forEach(([b, ld, nj, ls]) => { let c = 0, q = 0, my = false;
ls.forEach((l) => { q += l[1]; c += Math.round(toN(l[2]) * 100); my = my || !!l[2]; });
const tot = (c / 100).toFixed(2), mo = un === "$" && my ? tot : undefined;
(o["R" + g] = o["R" + g] || []).push({ k: "R" + g + r.m + b, ti: b.length === 10 ? wd(q)
+ " (rolled up)" : w, de: (b.length === 10 ? w + ": tap" : wd(q) + (on && mon(b) ? " " + on + " "
+ mL(b) : "") + (nj !== q ? " on " + String(nj) + (nj === 1 ? " job" : " jobs") : "") + " (of "
+ String(r.n) + " finished); tap the figure") + " for the list; each one is in " + tWhere(),
am: mo ? fmtM(tot) : un === "h" ? fmtH(tot) : wd(q), mo, n: q, dt: b.length === 10 ? b : ld
|| undefined, ln: ls.map((l, i) => ({ k: "t" + String(i), ti: (l[0] ? l[0] + ": " : "") + wd(l[1]),
mo: un === "$" && l[2] ? l[2] : undefined, n: l[1] })) }); }); }); });
const bm: Record<string, Job[]> = {};
p.arc.forEach((j) => { const m = (isoD(j.finishedOn) || isoD(j.start)).slice(0, 7);
(bm[m] = bm[m] || []).push(j); });
Object.keys(bm).sort().reverse().forEach((m) => { const js = bm[m];
let c = 0; js.forEach((j) => { c += Math.round(toN(j.money.paid) * 100); });
const tot = (c / 100).toFixed(2);
o.xo.push({ k: "Ao" + m, ti: mL(m) + ": " + String(js.length) + (js.length === 1 ? " job"
: " jobs"), n: js.length,
de: "Finished in " + mL(m) + ", paid " + fmtM(tot) + "; tap the amount for each job",
am: fmtM(tot), mo: tot, dt: mEnd(m), ln: js.map((j) => ({ k: j.id, jid: j.id, ti: j.id + " \u00b7 "
+ j.client + " - " + j.shortTitle, de: "Finished " + (j.finishedOn || j.start),
mo: j.money.paid, co: isCo(j) })) }); });
return o; };
//@end

export default function App() {
const t = useGrokTheme();
// Theme values used across the Page (short names keep the Page small).
const tBrd = t.border.default, tMut = t.text.secondary, tAcc = t.text.accent, tFf = t.font.family;
const tPri = t.text.primary, tRadL = t.radius.lg, tSub = t.bg.subtle, tElev = t.bg.elevated;
const tAccS = t.fill.accentSubtle, tStr = t.border.strong, tRadM = t.radius.md;
const [view, setView] = useState<View>("All jobs");
const [coOnly, setCoOnly] = useState(false);
const [col, setCol] = useState("All columns");
const [q, setQ] = useState("");
const [open, setOpen] = useState<Record<string, boolean>>({});
const [selB, setSelB] = useState("");
const [colB, setColB] = useState<Record<string, boolean>>({});
const [cardB, setCardB] = useState<Record<string, string>>({});
const [fullId, setFullId] = useState("");
const [fullB, setFullB] = useState("");
const [pnlPer, setPnlPer] = useState(DATA.moneySnapshot ? DATA.moneySnapshot.selectedPeriod : "");
const [tab, setTab] = useState("Home");
const [subs, setSubs] = useState<Record<string, string>>({});
const [tb, setTb] = useState("");
const [calW, setCalW] = useState(0);
const [calM, setCalM] = useState(0);
const [calD, setCalD] = useState("");
const [wide, setWide] = useState(true);
const [wOpen, setWOpen] = useState(""), [wAll, setWAll] = useState(false);
const boardRef = useRef<HTMLDivElement | null>(null);
const openerRef = useRef<HTMLButtonElement | null>(null);
const dialogRef = useRef<HTMLDivElement | null>(null);
const topCloseRef = useRef<HTMLButtonElement | null>(null);
const savedScroll = useRef({ wx: 0, wy: 0, bx: 0 });
const prevFull = useRef("");
const toggle = (id: string) => setOpen((m) => ({ ...m, [id]: !m[id] }));
const togB = (id: string) => setSelB((cur) => (cur === id ? "" : id));
const togColB = (ck: string) => setColB((m) => ({ ...m, [ck]: !m[ck] }));
const setJobB = (jid: string, bid: string) => setCardB((m) => ({ ...m, [jid]: bid }));
const openFull = (id: string, el: HTMLButtonElement) => {
savedScroll.current = { wx: typeof window !== "undefined" ? window.scrollX : 0,
wy: typeof window !== "undefined" ? window.scrollY : 0,
bx: boardRef.current ? boardRef.current.scrollLeft : 0 };
openerRef.current = el; prevFull.current = id; setFullB(""); setFullId(id); };
const closeFull = () => { setFullB(""); setFullId(""); };
useEffect(() => {
if (fullId) {
if (topCloseRef.current) topCloseRef.current.focus();
const focs = () => { const dlg = dialogRef.current;
if (!dlg) return [] as HTMLElement[];
return Array.from(dlg.querySelectorAll<HTMLElement>(FOCUS_SEL)).filter((el) =>
el.getClientRects().length > 0); };
const onKey = (ev: KeyboardEvent) => {
if (ev.key === "Escape") { ev.preventDefault(); setFullB(""); setFullId(""); return; }
if (ev.key === "Tab") { const dlg = dialogRef.current; if (!dlg) return;
const list = focs(); if (list.length === 0) { ev.preventDefault(); dlg.focus(); return; }
const first = list[0], last = list[list.length - 1], act = document.activeElement as
HTMLElement | null;
if (ev.shiftKey) { if (!act || !dlg.contains(act) || act === first) { ev.preventDefault();
last.focus(); } }
else if (!act || !dlg.contains(act) || act === last) { ev.preventDefault(); first.focus(); } } };
const onFocus = (ev: FocusEvent) => { const dlg = dialogRef.current, tgt = ev.target as Node |
null;
if (dlg && tgt && !dlg.contains(tgt)) { const list = focs();
if (list.length > 0) list[0].focus(); else dlg.focus(); } };
if (typeof window !== "undefined") { window.addEventListener("keydown", onKey);
document.addEventListener("focusin", onFocus);
return () => { window.removeEventListener("keydown", onKey);
document.removeEventListener("focusin", onFocus); }; }
return undefined; }
if (prevFull.current) { const s = savedScroll.current;
const restore = () => { if (typeof window !== "undefined") window.scrollTo(s.wx, s.wy);
if (boardRef.current) boardRef.current.scrollLeft = s.bx;
const el = openerRef.current; if (el && el.isConnected) el.focus({ preventScroll: true }); };
restore();
if (typeof window !== "undefined" && window.requestAnimationFrame)
window.requestAnimationFrame(restore);
prevFull.current = ""; }
return undefined; }, [fullId]);
useEffect(() => { if (typeof window === "undefined") return undefined;
const fit = () => setWide(window.innerWidth >= 760); fit();
window.addEventListener("resize", fit);
return () => window.removeEventListener("resize", fit); }, []);
if (!READY) return (<Page title={BIZ + " board"} width="wide"><Text>{LOAD_MSG}</Text></Page>);
const KA = K.arcJobs as ((p: { a: (unknown[] | Roll)[] }) => Job[]) | undefined;
const ARC: Job[] = KA ? KA({ a: DATA.arc || [] }) : [], AJ = DATA.jobs.concat(ARC);
const coSet: Record<string, boolean> = {};
AJ.forEach((j) => { if (isCo(j)) coSet[j.id] = true; });
(DATA.lostJobs || []).forEach((x) => { if (isCo(x)) coSet[x.id] = true; });
(DATA.reopenedArchived || []).forEach((x) => { if (x.isCallout) coSet[x.jobId] = true; });
(DATA.jobsMonth ? DATA.jobsMonth.jobs : []).forEach((x) => {
if (x.isCallout) coSet[x.jobId] = true; });
CO_S.dk = isDk(t.bg.base); CO_S.m = coSet;
const fullJob = fullId ? AJ.find((x) => x.id === fullId) : undefined;
const clearAll = () => { setView("All jobs"); setCoOnly(false); setCol("All columns");
setQ(""); };
const filtered = view !== "All jobs" || coOnly || col !== "All columns" || !!q;
const jobs = DATA.jobs.filter((j) => {
if (view === "Needs your eye" && j.needsEye.length === 0) return false;
if (view === "This week" && !j.thisWeek) return false;
if (view === "Stuck" && !j.stuck) return false;
if (coOnly && !isCo(j)) return false;
if (col !== "All columns" && j.column !== col) return false;
const hay = [j.id, j.title, j.client, j.siteAddress, j.clientPhone, j.clientEmail,
j.notes, j.crewNote || "", j.whyHere].join(" ").toLowerCase();
return !q || hay.indexOf(q.toLowerCase()) >= 0; });
const colBreakdown = (cn: string, bid: string, cards: Job[]): Breakdown => {
const base = DATA.breakdowns[bid]; if (!filtered && base) return base;
let inv = 0, paid = 0, ow = 0;
const toC = (s: string) => Math.round(toN(s) * 100);
const fromC = (c: number) => (c / 100).toFixed(2);
const allGst = cards.length === 0 || cards.every((j) =>
(j.moneyTaxSuffix !== undefined ? j.moneyTaxSuffix : DATA.taxSuffix) === DATA.taxSuffix);
const rows: BRow[] = cards.map((j) => { inv += toC(j.money.invoiced);
paid += toC(j.money.paid); ow += toC(j.money.owing);
const jsfx = j.moneyTaxSuffix !== undefined ? j.moneyTaxSuffix : DATA.taxSuffix;
return { id:j.id, label:j.id + " | " + j.client + " | " + j.shortTitle,
detail:"Inv " + fmtM(j.money.invoiced) + " / Paid " + fmtM(j.money.paid)
+ " / Owing " + fmtM(j.money.owing) + jsfx + " | " + j.whyHere,
amount:j.money.owing, co:isCo(j) }; });
return { id:bid, ref:base ? base.ref : 0, kind:"count", title:"Column: " + cn + " (filtered)",
figure:String(cards.length), expected:String(cards.length),
window:"Filtered jobs in " + cn + " as of " + DATA.refreshedAt, rows, extra:[],
moneyTotal:fromC(ow), note:"", totalLabel:"Total: " + String(cards.length)
+ (cards.length === 1 ? " job" : " jobs") + " | Inv " + fmtM(fromC(inv))
+ " / Paid " + fmtM(fromC(paid)) + " / Owing " + fmtM(fromC(ow))
+ (allGst ? DATA.taxSuffix : "") }; };
const boardRow: CSSProperties = { display:"flex", flexDirection:"row", flexWrap: "nowrap",
overflowX: "auto", gap:8, width:"100%", alignItems:"flex-start", paddingBottom:12, marginTop:8 };
const colBox: CSSProperties = { flex: "0 0 210px", width: 210, minWidth: 210, maxWidth: 210,
boxSizing:"border-box", background:tSub, border:"1px solid " + tBrd,
borderRadius:t.radius.xl, padding:8 };
const jobBox = (on: boolean): CSSProperties => ({ background:tElev,
border:"1px solid " + (on ? tStr : tBrd), borderRadius:tRadL,
padding:8, marginTop:6, cursor:"pointer", fontFamily:tFf, fontSize:12,
lineHeight:"1.35", wordBreak:"break-word", color:tPri });
const ln1: CSSProperties = { whiteSpace:"nowrap", overflow:"hidden", textOverflow:"ellipsis" };
const hlCard = (act: boolean): CSSProperties => ({ flex:"1 1 140px",
background:act ? tAccS : tElev,
border:"1px solid " + (act ? tAcc : tBrd), borderRadius:tRadL,
padding:"8px 12px", fontFamily:tFf, color:tPri, cursor:"pointer" });
const hlValBtn = (act: boolean): CSSProperties => ({ background:"transparent", border:0,
padding:0, cursor:"pointer", fontFamily:tFf, fontSize:t.font.metric.fontSize,
lineHeight:t.font.metric.lineHeight, fontWeight:600,
color:act ? tAcc : tPri, textDecoration:"underline", textAlign:"left" });
const numBtn = (act: boolean): CSSProperties => ({ background:act ? tAccS :
"transparent",
border:"1px solid " + (act ? tAcc : t.border.weak), borderRadius:t.radius.sm,
padding:"1px 5px", cursor:"pointer", fontFamily:tFf, fontSize:11, fontWeight:600,
color:tAcc });
const detBtn = (act: boolean): CSSProperties => ({ background:act ? t.fill.secondary : tSub,
border:"1px solid " + (act ? tStr : tBrd), borderRadius:t.radius.sm,
padding:"2px 6px", cursor:"pointer", fontFamily:tFf, fontSize:11, fontWeight:600,
color:tPri });
const chipBtn = (act: boolean): CSSProperties => ({ background:act ? tAccS :
tSub,
border:"1px solid " + (act ? tAcc : tBrd), borderRadius:tRadL,
padding:"4px 8px", cursor:"pointer", fontFamily:tFf, fontSize:12,
color:tPri });
const panelBox: CSSProperties = { background:tElev, border:"1px solid " + tAcc,
borderRadius:tRadL, padding:10, marginTop:8, fontFamily:tFf,
color:tPri };
const cardBdBox: CSSProperties = { background:tSub, border:"1px solid " + tAcc,
borderRadius:tRadM, padding:6, marginTop:6, fontFamily:tFf, color:tPri };
const blk: CSSProperties = { borderTop:"1px solid " + tBrd, marginTop:6,
paddingTop:6 };
const uniqCols: string[] = [];
DATA.columns.forEach((c) => { if (uniqCols.indexOf(c.name) < 0) uniqCols.push(c.name); });
const cols = ["All columns", ...uniqCols];
const vis = col === "All columns" ? DATA.columns : DATA.columns.filter((c) => c.name === col);
const colCards = (c: ColInfo) => jobs.filter((j) => j.column === c.name);
const shownCols = (filtered && col === "All columns") ? vis.filter((c) => colCards(c).length >
0) : vis;
const coBg = CO_S.dk ? "#7c3aed" : "#6d28d9", coBrd = CO_S.dk ? "#a78bfa" : "#5b21b6";
const coBtn = (<button type="button" data-callouts-only="1" aria-pressed={coOnly}
aria-label={"Call outs only, " + (coOnly ? "on" : "off")}
onClick={() => setCoOnly((x) => !x)} style={{minHeight:40, padding:"6px 12px", borderRadius:8,
border:coOnly ? "2px solid " + coBrd : "1px solid " + tBrd,
background:coOnly ? coBg : tElev, color:coOnly ? "#ffffff" : tPri,
fontFamily:tFf, fontSize:13, fontWeight:600, whiteSpace:"nowrap", cursor:"pointer"}}>
Call outs only</button>);
const allJobs = coOnly ? DATA.jobs.filter(isCo) : DATA.jobs;
const snapBids = new Set<string>([
...(DATA.moneySnapshot ? DATA.moneySnapshot.periods.flatMap((x) => Object.values(x.bIds)) : []),
...(DATA.jobsMonth ? [DATA.jobsMonth.breakdownId, ...DATA.jobsMonth.jobs.map((x) =>
x.breakdownId)] : [])]);
const roBids = new Set<string>([
...(DATA.reopenedArchivedBreakdownId ? [DATA.reopenedArchivedBreakdownId] : []),
...(DATA.reopenedArchived ? DATA.reopenedArchived.map((x) => x.breakdownId) : [])]);
const activeTop = selB && selB !== DATA.weekBreakdownId && selB !== DATA.heldTimeBreakdownId
&& !snapBids.has(selB) && !roBids.has(selB) ? DATA.breakdowns[selB] : undefined;
const activeHeldTime = DATA.heldTimeBreakdownId && selB === DATA.heldTimeBreakdownId
? DATA.breakdowns[DATA.heldTimeBreakdownId] : undefined;
const activeReopened = selB && roBids.has(selB) ? DATA.breakdowns[selB] : undefined;
const activeWeek = selB === DATA.weekBreakdownId ? DATA.breakdowns[DATA.weekBreakdownId] :
undefined;
// v4.42-tabs: tabs and sub-tabs, state only; nothing left out.
const SUBS: Record<string, string[]> = { "Home": ["Board", "Needs action", "All jobs"],
"This week": ["By day", "By crew", "Visits & waits"], "Calendar": ["Week", "Month"],
"Finance": ["Money", "Quotes", "Invoices", "Overdue", "Paid"],
"Other": ["Time", "Costs", "Notes", "Records"] };
const sub = subs[tab] || SUBS[tab][0], at = tab + "/" + sub;
const goTab = (x: string) => { setTab(x); setTb(""); };
const goSub = (x: string) => { setSubs((m) => ({ ...m, [tab]: x })); setTb(""); };
const goRec = () => { setTab("Other"); setSubs((m) => ({ ...m, Other: "Records" }));
setTb("r:off"); };
const u: UI = { tb, tog: (id: string) => setTb((c) => (c === id ? "" : id)), go: openFull,
mut: tMut, brd: tBrd, acc: tAcc, accSub: tAccS,
elev: tElev, pri: tPri, ff: tFf, rad: tRadL, numBtn,
box: panelBox };
const AD = isoD(DATA.asOf);
const nm = (j: Job) => j.client + " - " + j.shortTitle;
const jBy: Record<string, Job> = {};
AJ.forEach((j) => { jBy[j.id] = j; });
const KY = K.yrRows as ((p: { arc: Job[] }) => Record<string, TR[]>) | undefined;
const X: Record<string, TR[]> = KY ? KY({ arc: ARC }) : {};
"xl xp xc xil xq xk xo".split(" ").forEach((k) => { X[k] = X[k] || []; });
const allLost = coOnly ? X.xl.filter((r) => !!r.co) : X.xl;
// A group's month roll-up lines (size guard level 2), by its id: G and GW add them to every group.
const RL = (id: string) => X["R" + id] || [];
const NOFF = nOf(X.xo.concat(RL("r:off")));
const tm = (s: string) => { const m = /[0-9]{4} (.+)$/.exec(s || ""); return m ? m[1] : ""; };
const grpBy = (rs: TR[], f: (r: TR) => string[]) => { const m: Record<string, TR[]> = {};
rs.forEach((r) => f(r).forEach((x) => { (m[x] = m[x] || []).push(r); })); return m; };
const tR = (k: string, v: (j: Job) => string | undefined) => DATA.jobs.filter((j) => !!v(j))
.map((j) => ({ k: k + j.id, jid: j.id, ti: nm(j), de: v(j) }));
const mR = (k: string, v: (j: Job) => string | undefined, bk: string, de?: (j: Job) => string) =>
AJ.filter((j) => !!v(j) && !!j.bIds[bk]).map((j): TR => ({ k: k + j.id, jid: j.id,
ti: nm(j), de: de ? de(j) : j.column, am: fmtM(v(j) || ""), mo: v(j), bid: j.bIds[bk] }));
const naG: [string, (j: Job) => string][] = [["Needs your eye", (j) => j.needsEye.join("; ")],
["Overdue", (j) => j.overdueDays > 0 ? String(j.overdueDays) + " days overdue" : ""],
["Stuck", (j) => j.stuck ? (j.stuckReasons || []).join("; ") || j.whyHere || "Stuck" : ""],
["Blocked", (j) => j.blocked ? j.whyHere || "Blocked" : ""],
["Waiting on someone", (j) => j.waits.join("; ")]];
// A job's money chip as a figure (opens the same breakdown as the card's chip).
const chip = (j: Job) => ({ am: j.bIds.moneyChip ? j.moneyChip : "", bid: j.bIds.moneyChip });
const wk: TR[] = DATA.week.map((w, i) => ({ k: "w" + i, jid: w.jobId, ti: w.text,
de: w.label, bad: w.overdue ? "Overdue" : undefined, dt: w.date })).sort(byDt);
const wkDay = grpBy(wk, (r) => [r.de || ""]);
const crew = grpBy(wk, (r) => { const j = r.jid ? jBy[r.jid] : undefined;
const vc = (j && j.visits || []).flatMap((v) => isoD(v.start) === r.dt && v.crew
? v.crew.split(", ") : []);
const ps = vc.length ? vc : j && j.time ? j.time.people.map((x) => x.label) : [];
return ps.length ? Array.from(new Set(ps)) : ["Unassigned"]; });
const crewK = Object.keys(crew).sort((a, b) => +(a === "Unassigned") - +(b === "Unassigned")
|| a.localeCompare(b));
const visR: TR[] = DATA.jobs.flatMap((j) => (j.visits || []).map((v, i) => ({
k: "v" + j.id + "." + i, jid: j.id, ti: v.purpose + ": " + v.start + (v.end ? " to " + v.end : "")
+ vCr(v), de: nm(j) + (v.offDay ? " \u00b7 Booked " + v.offDay : ""), bad: v.clash ? "Visit clash"
: v.crew === "" ? "Needs a crew" : undefined, dt: isoD(v.start) }))).sort(byDt);
const waitR: TR[] = DATA.jobs.flatMap((j) => j.waitRows.map((w, i) => ({ k: "a" + j.id + "." + i,
jid: j.id, ti: w.wait, de: nm(j) + (w.who && w.who.toLowerCase() !== "owner" ? " \u00b7 " + w.who
: "") + (w.expectedBy ? " \u00b7 by " + w.expectedBy : "") })));
const qOpen = (q: Q) => !q.isAccepted
&& !/accept|declin|lost|cancel|expir|supersed|reject/i.test(q.status || "");
// Row keys: job id + "." + the index in the job's own list (before any filter), unique on a tab.
const qR = (f: (q: Q) => boolean): TR[] => AJ.flatMap((j) => j.quotes.flatMap((q, i) => f(q) ? [{
k: "q" + j.id + "." + i, jid: j.id, ti: nm(j), de: qHdr(q), am: q.total ? fmtM(q.total) : "",
mo: q.total || undefined, ln: lnB(q.lines.filter((x) => !x.isVariation).map((x, n) => ({
k: "l" + n, ti: lnTxt(x, DATA.exSuffix), mo: x.total })), q.total, "GST and other differences"),
dt: isoD(q.sentOn) || isoD(q.validUntil) }] : []));
const qAcc = (q: Q) => !!q.isAccepted || /accept/i.test(q.status || "");
const invR = AJ.flatMap((j) => j.invoices.map((x, i) => {
const g = x.isCredit ? "c" : x.isDraft ? "d" : x.status !== "cancelled" && !x.badTotal
&& toN(x.owing) > 0 ? "o" : !x.badTotal && !x.needsReview && !x.unverified
&& x.status !== "cancelled" ? "p" : "x";
const rf = g === "o" ? x.owing : (x.isCredit ? "-" : "") + x.total;
const am = x.badTotal ? x.badTotalDisplay || "total missing" : fmtM(rf);
const r: TR = { k: "i" + j.id + "." + i, jid: j.id, ti: x.id + (x.label ? " - " + x.label : "")
+ " \u00b7 " + nm(j), de: [x.kind, invMeta(x)].filter(Boolean).join(" \u00b7 "),
am, mo: g === "x" ? undefined : rf, ln: am.indexOf("$") < 0 ? undefined
: lnB([{ k: "t", ti: x.id + " " + x.kind + " total", mo: g === "o" ? x.total : rf }]
.concat(g === "o" ? [{ k: "r", ti: "Received", mo: "-" + x.paid },
{ k: "c", ti: "Credited", mo: "-" + (x.credited || "") }] : []), rf, "Other differences"),
dt: isoD(x.sentOn) || isoD(x.due) };
return { g, x, r }; }));
const invG = (g: string) => invR.filter((v) => v.g === g).map((v) => v.r);
const odR: TR[] = [], holdR: TR[] = [];
invR.forEach((v) => { const d = isoD(v.x.due);
if (v.g !== "o" || !AD || !d || d >= AD || !DATA.moneyStatus.verified) return;
const n = Math.round((dObj(AD).getTime() - dObj(d).getTime()) / 86400000);
if (!v.x.chase || v.x.chase === "on") odR.push({ ...v.r, k: "d" + v.r.k, bad: String(n)
+ (n === 1 ? " day overdue" : " days overdue") });
else holdR.push({ ...v.r, k: "h" + v.r.k, de: (v.x.chaseLabel || "On hold") + " \u00b7 due "
+ v.x.due }); });
const payR: TR[] = AJ.flatMap((j) => j.payments.map((x, i): TR => ({ k: "p" + j.id + "." + i,
jid: j.id, ti: nm(j), de: x.id + " on " + x.invoiceId + (x.receivedOn ? " \u00b7 " + x.receivedOn
: "") + (x.howKnown ? " \u00b7 " + x.howKnown : ""), am: fmtM(x.amount), mo: x.amount,
ln: [{ k: "p", ti: x.id + " on " + x.invoiceId, de: x.receivedOn, mo: x.amount }],
dt: isoD(x.receivedOn) }))).concat(X.xp);
const RMS = DATA.reminders;
const calR: TR[] = AJ.flatMap((j) => { const o: TR[] = [], n = nm(j);
const add = (s: string, w: string, bad?: boolean) => { const d = isoD(s);
if (d) o.push({ k: "c" + o.length, jid: j.id, ti: w, de: n, dt: d,
bad: bad ? "1" : undefined }); };
add(j.start, "Start"); if (!j.finishedOn) add(j.finish, "Planned end");
add(j.finishedOn, "Finished");
(j.visits || []).forEach((v) => add(v.start, v.purpose + (tm(v.start) ? " " + tm(v.start)
+ (tm(v.end) ? "-" + tm(v.end) : "") : "") + vCr(v)));
if (j.nextDue && !(j.done && j.paid)) add(j.nextDue, "Next: " + j.nextStep);
j.invoices.forEach((x) => { if (!x.isDraft && !x.isCredit && toN(x.owing) > 0) add(x.due,
"Invoice " + x.id + " due (owing)", !!AD && isoD(x.due) < AD); });
j.quotes.forEach((q) => { if (qOpen(q)) add(q.validUntil, "Quote " + q.id + " valid until"); });
return o.map((r) => ({ ...r, k: j.id + r.k })); }).concat(X.xk, RL("cal"),
RMS ? RMS.cal : []);
const win = (rs: TR[]) => winRows(rs, AD);
const G = (id: string, h: string, rows: TR[]) => (<K.Grp key={id} id={id} h={h}
rows={rows.concat(RL(id))} u={u} />);
const GW = (id: string, h: string, rs: TR[], what: string) => { const w = win(rs.concat(RL(id)));
return (<K.Grp key={id} id={id} h={h} rows={w[0]} old={w[1]} u={u} what={what} />); };
const note = (k: string, x: string) => (<div key={k} style={{fontSize:13, color:tMut,
marginTop:8, padding:"8px 12px", background:tSub, border:"1px solid " + tBrd,
borderRadius:tRadM}}>{x}</div>);
const winNotes = Object.keys(CAP_WIN).map((k) => note("w" + k, CAP_WIN[k]));
const srcChips = DATA.sources.length > 0 ? <div style={{display:"flex", flexWrap:"wrap", gap:6,
marginTop:8, marginBottom:6}}>{DATA.sources.map((s) => <Status key={s.app}
tone={s.ok ? "success" : "warning"}>{s.text}</Status>)}</div> : null;
const hlCards = (<div style={{display:"flex", flexWrap:"wrap", gap:8, width:"100%", marginTop:8}}>
{DATA.headlines.map((h) => { const onVal = selB === h.breakdownId;
const onDet = !!h.detailBreakdownId && selB === h.detailBreakdownId;
return (<div key={h.key} style={hlCard(onVal || onDet || (!!h.more && selB ===
h.more.breakdownId))} onClick={() => togB(h.breakdownId)}>
<div><button type="button" style={hlValBtn(onVal)} onClick={(ev:
MouseEvent<HTMLButtonElement>) => {
ev.stopPropagation(); togB(h.breakdownId); }}>{h.value}</button></div>
<div style={{fontSize:12, color:tMut, marginTop:2}}>{h.label}</div>
{h.detail ? <div style={{marginTop:4}}>{h.detailBreakdownId ? (<button type="button"
style={numBtn(onDet)} onClick={(ev: MouseEvent<HTMLButtonElement>) => {
ev.stopPropagation(); togB(h.detailBreakdownId || ""); }}>{h.detail}</button>)
: <span style={{fontSize:11, color:tMut}}>{h.detail}</span>}</div> : null}
{h.more ? <div style={{marginTop:2}}><button type="button"
style={numBtn(selB === h.more.breakdownId)} onClick={(ev) => { ev.stopPropagation();
togB(h.more ? h.more.breakdownId : ""); }}>{h.more.text}</button></div> : null}</div>); })}
</div>);
// Gap fix A: one line per warning kind, tap opens its list
const mSt = DATA.moneyStatus, vS = (l?: VW[]) => (l || []).map((v) => v.summary);
const nS = (l: string[], a: string, b: string) => String(l.length) + (l.length === 1 ? a : b);
const vcl = vS(DATA.doubleBookings), vnc = vS(DATA.visitNoCrew), vwl = vS(DATA.visitWarnings);
const XG = DATA.groups || [], bOd = XG.flatMap((g) => g.rows.filter((r) => g.id === "m:bill"
&& r.bad).map((r) => r.ti + " " + r.am + ": " + r.de));
const WL = ([["m", mSt.bannerTitle || "I can't check money right now", mSt.verified ? []
: [mSt.bannerDetail, mSt.bannerAction, mSt.lastGoodSummary].filter((x) => !!x), tStr],
["c", DATA.dbLine || "", vcl, "#b71c1c"],
["n", nS(vnc, " visit needs a crew", " visits need a crew"), vnc, "#b45309"],
["w", nS(vwl, " visit booked when you're off", " visits booked when you're off"), vwl, "#b45309"],
["b", nS(bOd, " bill overdue", " bills overdue"), bOd, "#b71c1c"],
["p", "Not every job fits on this Page", CAP_NOTE ? [CAP_NOTE] : [], tStr]] as
[string, string, string[], string][]).filter((x) => x[2].length
|| (x[0] === "m" && !mSt.verified));
// Gap fix E (G09): one reminders line on Home > Board (the next one due); every one is on
// Finance > Money (Business reminders).
const remLine = RMS && RMS.ti ? <div style={{marginTop:8}}><Text>{RMS.ti}</Text></div> : null;
const topHl = !!activeTop && DATA.headlines.some((h) => [h.breakdownId, h.detailBreakdownId,
h.more && h.more.breakdownId].includes(selB));
const topBox = activeTop ? <BreakdownBox b={activeTop} close={() => setSelB("")} box={panelBox}
mut={tMut} brd={tBrd} acc={tAcc} /> : null;
const needsYou = DATA.needsYouTime && DATA.needsYouTime.length > 0 ? (
<Section heading="Needs you" actions={DATA.heldTimeBreakdownId ? (<button type="button"
style={numBtn(selB === DATA.heldTimeBreakdownId)} data-held-time-btn="1"
onClick={() => togB(DATA.heldTimeBreakdownId || "")}>
{String(DATA.needsYouTime.length) + " held"}</button>) : undefined}>
{activeHeldTime ? <BreakdownBox b={activeHeldTime} close={() => setSelB("")} box={panelBox}
mut={tMut} brd={tBrd} acc={tAcc} /> : null}
<div data-needs-you-time="1" style={{background:tElev,
border:"1px solid " + tBrd, borderRadius:tRadL, marginTop:6, overflow:"hidden",
fontFamily:tFf, color:tPri}}>
<HeldBox rows={DATA.needsYouTime} mut={tMut} brd={tBrd}
acc={tAcc} /></div></Section>) : null;
const checks = DATA.checks.length ? <Section heading="Check these">
<Rows rows={DATA.checks.map((c) => ({
title:c }))} /></Section> : null;
return (<Page title={DATA.business + " board"} summary={"Job board as of " + DATA.refreshedAt
+ ". Tap any figure for its breakdown; tap a job for full detail."} width="wide">
<Text>{"As of " + DATA.refreshedAt + ". Every number opens its breakdown."}</Text>
{hlCards}{topHl ? topBox : null}
{(wAll || WL.length < 4 ? WL : WL.slice(0, 2)).map(([k, x, ls, c]) => (
<div key={k}><button type="button" data-warn={k} aria-expanded={wOpen === k}
onClick={() => setWOpen(wOpen === k ? "" : k)} style={{...chipBtn(false), ...(k == "c" ? {} : ln1),
display:"block",
width:"100%", textAlign:"left", border:"2px solid " + c, color:c, marginTop:6, fontSize:13,
fontWeight:600}}>
{"\u26a0 " + x + " \u25be"}</button>
{wOpen === k ? <div data-warn-list={k} data-visit-clashes={k === "c" ? "1" : undefined}
data-visit-warnings={k === "w" ? "1" : undefined} style={{border:"1px solid " + c,
borderRadius:tRadM, padding:"6px 10px", fontFamily:tFf, fontSize:13}}>
{ls.map((v, i) => <div key={String(i)}>{v}</div>)}
</div> : null}</div>))}
{!wAll && WL.length > 3 ? <button type="button" data-warn-more="1" onClick={() => setWAll(true)}
style={numBtn(false)}>{"+" + String(WL.length - 2)
+ " more warnings"}</button> : null}
<K.TabRow ls={Object.keys(SUBS)} on={tab} set={goTab} top={true} nm="Board tabs" u={u} />
<K.TabRow ls={SUBS[tab]} on={sub} set={goSub} nm={tab + " views"} u={u} />
<div data-tab-panel={at} style={{fontFamily:tFf, color:tPri}}>
{at === "Home/Board" ? (<>{srcChips}
<div style={{display:"flex", flexWrap:"wrap", gap:6, width:"100%", marginTop:8}}>
{DATA.tiles.map((x) => <button type="button" key={x.key} style={chipBtn(selB === x.breakdownId)}
onClick={() => togB(x.breakdownId)}><span style={{fontWeight:600, color:tAcc}}>
{String(x.value)}</span>{" " + x.label}</button>)}</div>
{remLine}{topHl ? null : topBox}{needsYou}
<Section heading="Board">
<div style={{display:"flex", flexWrap:"wrap", gap:10, width:"100%", alignItems:"flex-end"}}>
<Segmented options={["All jobs", "Needs your eye", "This week", "Stuck"]} value={view}
onChange={setView} />
{coBtn}
<Select options={cols} value={col} onChange={setCol} label="Column" />
<Input label="Search" value={q} onChange={setQ} placeholder="Client, address, or job" /></div>
<div style={{...FX, flexWrap:"wrap", gap:8, marginTop:8, fontSize:12, color:tMut}}>
<div style={{display:"flex", alignItems:"center", gap:8}}>
{filtered ? <span>{"Showing " + String(jobs.length) + (coOnly ? (jobs.length === 1
? " call out of " : " call outs of ") : " of ") + String(DATA.jobs.length)
+ " jobs"}</span> : null}
{filtered ? <Button label="Clear filters" onClick={clearAll} variant="quiet" /> : null}</div>
{shownCols.length > 1 ? <span>Swipe for more columns -&gt;</span> : null}</div>
{filtered && jobs.length === 0 ? (<div style={{padding:14, marginTop:8, background:tSub,
border:"1px solid " + tBrd, borderRadius:tRadL, fontFamily:tFf,
fontSize:13, color:tMut}}><div>{coOnly ? (view === "All jobs" && col === "All columns" && !q
? "No call outs." : "No call outs match your filter or search.")
: "No jobs match your filter or search."}</div>
<div style={{marginTop:8}}><Button label="Clear filters" onClick={clearAll} variant="quiet" />
</div></div>)
: (<div ref={boardRef} data-board-row="1" style={boardRow}>{shownCols.map((c) => {
const cards = colCards(c), showCb = !!colB[c.key];
return (<div key={c.key} style={colBox}><div style={{...FX, gap:6}}><Text>{c.name}</Text>
<button type="button" style={numBtn(showCb)} onClick={() =>
togColB(c.key)}>{String(cards.length)}</button>
</div>
{CAP_WIN[c.key] ? <button type="button" data-page-window="1" style={{...NO_BTN, textAlign:"left",
fontSize:12, color:tMut, marginTop:4, fontFamily:"inherit"}}
onClick={NOFF ? goRec : undefined}>
{CAP_WIN[c.key]}
{NOFF ? <span style={{color:tAcc, fontWeight:600}}>{" Open the list \u203a"}</span> : null}
</button> : CAP_HID[c.key] ? <div data-page-cap-col="1"
style={{fontSize:12, color:tMut, marginTop:4}}>{"+ " + String(CAP_HID[c.key])
+ " paid and done job" + (CAP_HID[c.key] === 1 ? "" : "s")
+ " not in this column (see the note at the top)"}</div> : null}
{showCb ? <BreakdownBox b={colBreakdown(c.name, c.breakdownId, cards)} close={() => togColB(c.key)}
compact={true} box={cardBdBox} mut={tMut} brd={tBrd}
acc={tAcc} /> : null}
{cards.map((j) => <K.Card key={j.id} j={j} on={!!open[j.id]} blk={blk} cbId={cardB[j.id] || ""}
openB={(id: string) => setJobB(j.id, id)} openFull={openFull} box={jobBox(!!open[j.id])} ln1={ln1}
trk={tBrd} fil={tStr} mut={tMut} brd={tBrd}
acc={tAcc} numBtn={numBtn} detBtn={detBtn} bdBox={cardBdBox} tap={() => toggle(j.id)} />)}
</div>); })}</div>)}</Section></>) : null}
{at === "Home/Needs action" ? (<>{naG.map((g) => G("na:" + g[0], g[0], DATA.jobs.filter((j) =>
!!g[1](j)).map((j) => ({ k: g[0] + j.id, jid: j.id, ti: nm(j), de: g[1](j),
...(g[0] === "Overdue" ? chip(j) : {}) }))))}
{G("na:d", "Drafts waiting for your yes", invR.filter((v) => v.x.isDraft).map((v) => v.r))}
{needsYou}
{DATA.reopenedArchived && DATA.reopenedArchived.length > 0 ? (
<Section heading="Reopened archived jobs" actions={DATA.reopenedArchivedBreakdownId ? (
<button type="button" style={numBtn(selB === DATA.reopenedArchivedBreakdownId)}
data-reopened-archived-btn="1"
onClick={() => togB(DATA.reopenedArchivedBreakdownId || "")}>
{String(DATA.reopenedArchived.length) + " reopened"}</button>) : undefined}>
{activeReopened ? <BreakdownBox b={activeReopened} close={() => setSelB("")} box={panelBox}
mut={tMut} brd={tBrd} acc={tAcc} /> : null}
<div data-reopened-archived="1" style={{background:tElev,
border:"1px solid " + tBrd, borderRadius:tRadL, marginTop:6, overflow:"hidden",
fontFamily:tFf, color:tPri}}>
{DATA.reopenedArchived.map((ra, ri) => (
<div key={ra.jobId} data-reopened-job={ra.jobId} style={{padding:"10px 12px",
borderTop:ri ? "1px solid " + tBrd : 0}}>
<div style={{...FX, gap:8, flexWrap:"wrap"}}>
<div style={{...FXI, fontWeight:600, fontSize:14}}><span>{ra.client + " - " + ra.shortTitle}</span>
<CoTag on={ra.isCallout || !!CO_S.m[ra.jobId]} /></div>
<button type="button" style={numBtn(selB === ra.breakdownId)}
data-reopened-owing={ra.jobId} onClick={() => togB(ra.breakdownId)}>
{fmtM(ra.owing) + " owing"}</button></div>
<div style={{fontSize:13, color:tMut, marginTop:2}}>
{"Archived Done job (" + ra.jobId + ") - " + ra.reason
+ ". Card stays hidden until you say yes."}</div>
<div style={{fontSize:13, color:tAcc, fontWeight:600, marginTop:3}}>{ra.offer}</div>
</div>))}</div></Section>) : null}
{checks}</>) : null}
{at === "Home/All jobs" ? (<><div style={{display:"flex", flexWrap:"wrap", alignItems:"center",
gap:8, marginTop:10}}>{coBtn}
{coOnly ? <span style={{fontSize:12, color:tMut}}>{String(allJobs.length)
+ (allJobs.length === 1 ? " call out" : " call outs") + " of " + String(DATA.jobs.length)
+ " jobs"}</span> : null}
{coOnly ? <Button label="Clear filters" onClick={() => setCoOnly(false)} variant="quiet" />
: null}</div>
{coOnly && allJobs.length === 0 ? note("noco", "No call outs.") : DATA.columns.map((c) => {
const cs = allJobs.filter((j) => j.column === c.name);
if (coOnly && cs.length === 0) return null;
return (<div key={c.key}>{G("all:" + c.key, c.name, cs.map((j) => ({ k: j.id, jid: j.id,
ti: nm(j), de: j.whyHere, ...chip(j) })))}
{!coOnly && CAP_WIN[c.key] ? note("w", CAP_WIN[c.key]) : null}</div>); })}
{allLost.length ? G("all:lost", "Lost & cancelled (" + String(allLost.length)
+ "), not in any column", allLost) : null}</>) : null}
{tab === "This week" ? (<div style={{display:"flex", flexWrap:"wrap", alignItems:"center", gap:8,
marginTop:12, fontSize:13, color:tMut}}><span>{"This week (" + DATA.weekWindow
+ ")"}</span>{DATA.weekBreakdownId ? <button type="button" data-week-btn="1"
style={numBtn(selB === DATA.weekBreakdownId)} onClick={() => togB(DATA.weekBreakdownId)}>
{String(DATA.week.length) + " items"}</button> : null}</div>) : null}
{tab === "This week" && activeWeek ? <BreakdownBox b={activeWeek} close={() => setSelB("")}
box={panelBox} mut={tMut} brd={tBrd} acc={tAcc} /> : null}
{at === "This week/By day" ? (wk.length ? Object.keys(wkDay).map((d) => G("day:" + d, d,
wkDay[d].map((r) => ({ ...r, de: "" })))) : G("day", "This week", []))
: null}
{at === "This week/By crew" ? (wk.length ? crewK.map((p) => G("crew:" + p, p, crew[p]))
: G("crew", "This week", [])) : null}
{at === "This week/Visits & waits" ? (<>{G("visits", "Visits", visR)}
{G("waits", "Waiting on someone", waitR)}</>) : null}
{tab === "Calendar" ? <K.CalView u={u} month={sub === "Month"} off={sub === "Month" ? calM : calW}
setOff={sub === "Month" ? setCalM : setCalW} day={calD} setDay={setCalD}
ad={AD || new Date().toISOString().slice(0, 10)} items={calR} wide={wide} /> : null}
{XG.filter((g) => g.page === at).map((g) => G(g.id, g.heading, g.rows.map((r) => ({ ...r,
jid:r.jobId, bid:r.bdId })))) }
{at === "Finance/Money" ? (<>{topHl ? null : topBox}
{(DATA.moneySnapshot || DATA.jobsMonth) ? (
<K.MoneySnapBox ms={DATA.moneySnapshot} jm={DATA.jobsMonth} jmMap={DATA.jobsMonthByPeriod}
per={pnlPer} setPer={setPnlPer}
selB={selB} togB={togB} elev={tElev} sub={tSub} pri={tPri}
mut={tMut} brd={tBrd} acc={tAcc} accSub={tAccS}
ff={tFf} radLg={tRadL}
box={panelBox} />) : note("m", "No money snapshot yet.")}</>) : null}
{at === "Finance/Quotes" ? (<>{G("q:open", "Open quotes", qR(qOpen).sort(byDt))}
{GW("q:acc", "Accepted quotes", qR((q) => !qOpen(q) && qAcc(q)),
"accepted quotes")}
{GW("q:oth", "Declined, lost or closed quotes", qR((q) => !qOpen(q) && !qAcc(q)).concat(X.xq),
"closed quotes")}</>) : null}
{at === "Finance/Invoices" ? (<>{G("i:owe", "Owing", invG("o"))}
{G("i:draft", "Drafts, not sent", invG("d"))}
{G("i:stb", "Still to bill", mR("s", (j) => j.stillToBill, "still_to_bill"))}
{invG("x").concat(RL("i:chk")).length ? G("i:chk", "Check these invoices", invG("x"))
: null}
{GW("i:paid", "Paid invoices", invG("p"), "paid invoices")}
{GW("i:cred", "Credit notes", invG("c").concat(X.xc), "credit notes")}
{X.xil.length ? G("i:lost", "On lost & cancelled jobs", X.xil) : null}</>) : null}
{at === "Finance/Overdue" ? (<>{G("o:od", "Overdue", odR)}
{holdR.concat(RL("o:hold")).length ? G("o:hold", "Past due, on hold (payment plan or dispute)",
holdR) : null}</>)
: null}
{at === "Finance/Paid" ? (<>{GW("p:pay", "Payments received", payR, "payments")}
{G("p:mon", "Payments by month", K.payMon({ rs: payR.concat(RL("p:pay")) }))}
{NOFF ? note("pa", "Every payment is here, including the " + String(NOFF)
+ " paid-and-done job" + (NOFF === 1 ? "" : "s")
+ " no longer on the board columns (the board shows the last "
+ String(WIN_DAYS) + " days, " + String(WIN_MAX) + " at most).") : null}</>) : null}
{at === "Other/Time" ? (<>{needsYou}
{G("t:hrs", "Hours by job", AJ.filter((j) => !!(j.time && j.bIds.hours))
.map((j): TR => ({
k: "h" + j.id, jid: j.id, ti: nm(j), de: j.time ? j.time.people.map((x) => x.label + " "
+ x.hoursLabel).join(", ") : "", am: j.time ? j.time.totalLabel : "", bid: j.bIds.hours })))}
{G("t:lab", "Labour cost", mR("l", (j) => j.labourCost, "labour_cost", (j) =>
j.labourSourceLabel || j.column))}</>) : null}
{at === "Other/Costs" ? (<>{G("c:rec", "Receipts", mR("r", (j) => j.receiptsCost,
"receipts_cost"))}
{G("c:est", "Estimated cost", mR("e", (j) => j.estCost, "est_cost"))}
{G("c:act", "Actual cost", mR("a", (j) => j.actualCost, "actual_cost", (j) => j.costMismatch
? "Cost mismatch (summed)" : j.costPartial ? "Recorded so far" + (j.costMissing.length
? " (missing: " + j.costMissing.join(", ") + ")" : "") : "Actual cost"))}
{G("c:prof", "Job profit" + (DATA.jobProfitNote ? " (" + DATA.jobProfitNote + ")" : ""), mR("f",
(j) => j.profit && j.profit.label.indexOf("Deposit held") ? j.profit.profit : "", "profit", (j) =>
j.profit ? j.profit.label + (j.profit.marginPct !== null ? " \u00b7 " + String(j.profit.marginPct)
+ "%" : "") : ""))}</>) : null}
{at === "Other/Notes" ? (<>{G("n:notes", "Job notes", tR("n", (j) => j.notes))}
{G("n:crew", "Crew notes (owner-only)", tR("c", (j) => j.crewNote))}
{G("n:chk", "Still to check", tR("k", (j) => j.openChecks))}
{G("n:skip", "Skipped steps", tR("x", (j) => j.notNeeded))}</>) : null}
{at === "Other/Records" ? (<>{srcChips}
{note("r", "Everything on this Page is also in " + tWhere()
+ ". Ask me for any job or breakdown.")}
{CAP_NOTE ? note("cap", CAP_NOTE) : null}
{X.xl.length ? G("r:lost", "Lost & cancelled (" + String(X.xl.length) + ")", X.xl) : null}
{NOFF ? G("r:off", "Paid & done jobs off the board columns (" + String(NOFF)
+ ")", X.xo) : null}
{winNotes}{checks}</>) : null}
</div>
{fullJob ? <K.FullJobPanel j={fullJob} close={closeFull} fbId={fullB} openFb={setFullB}
dialogRef={dialogRef} topCloseRef={topCloseRef} bg={t.bg.base} elev={tElev}
sub={tSub} pri={tPri} mut={tMut} brd={tBrd}
brdStr={tStr} acc={tAcc} accSub={tAccS} ff={tFf}
radMd={tRadM} radLg={tRadL} bdBox={panelBox} /> : null}
</Page>); }
"""
 return head,body
# Compact Board Page: the template above is minified (types kept) and DATA is packed (LZMA +
# 91-char text) and unpacked at load into exactly the board JSON. Paid & Done jobs: the last
# PAGE_DONE_DAYS days, PAGE_DONE_MAX at most; the rest: one line.
PAGE_CAP_BYTES=250_000
PAGE_PART0_BYTES=50_000
PAGE_PART_BYTES=20_000
PAGE_DONE_DAYS=30
PAGE_DONE_MAX=15
PAGE_LOADER=r"""
const unpackB91 = (c: number) => c - 33 - (c > 34 ? 1 : 0) - (c > 42 ? 1 : 0) - (c > 92 ? 1 : 0);
const unlzma = (src: number[], at: number, n: number): Uint8Array => {
const out = new Uint8Array(n), P = new Uint16Array(7991).fill(1024), bad = () => {
throw new Error("Board data is damaged"); };
let ip = at + 5, rg = 4294967295, cd = 0, op = 0, st = 0, r0 = 0, r1 = 0, r2 = 0, r3 = 0;
if (src.length < ip) bad();
for (let i = at + 1; i < at + 5; i++) cd = cd * 256 + src[i];
const norm = () => { if (rg < 16777216) { if (ip >= src.length) bad();
rg *= 256; cd = cd * 256 + src[ip++]; } };
const bit = (i: number): number => {
const b = (rg >>> 11) * P[i]; let r = 0;
if (cd < b) { rg = b; P[i] += (2048 - P[i]) >> 5; }
else { rg -= b; cd -= b; P[i] -= P[i] >> 5; r = 1; }
norm(); return r; };
const tree = (b: number, k: number): number => { let m = 1;
for (let i = 0; i < k; i++) m = m * 2 + bit(b + m); return m - (1 << k); };
const rtree = (b: number, k: number): number => { let m = 1, s = 0;
for (let i = 0; i < k; i++) { const x = bit(b + m); m = m * 2 + x; s += x << i; } return s; };
const len = (b: number): number => !bit(b) ? tree(b + 2, 3) : !bit(b + 1) ? 8 + tree(b + 130, 3)
: 16 + tree(b + 258, 8);
while (op < n) {
if (!bit(st << 4)) {
const lb = 1847 + 768 * (op ? out[op - 1] >> 5 : 0); let s = 1;
if (st > 6) { if (r0 >= op) bad(); let mb = out[op - r0 - 1];
do { const m = (mb >> 7) & 1; mb <<= 1; const x = bit(lb + ((1 + m) << 8) + s); s = s * 2 + x;
if (m !== x) break; } while (s < 256); }
while (s < 256) s = s * 2 + bit(lb + s);
out[op++] = s - 256; st = st < 4 ? 0 : st < 10 ? st - 3 : st - 6; continue; }
let l: number;
if (bit(192 + st)) {
if (!bit(204 + st)) {
if (!bit(240 + (st << 4))) { st = st < 7 ? 9 : 11; if (r0 >= op) bad();
out[op] = out[op - r0 - 1]; op++; continue; } }
else { let d: number;
if (!bit(216 + st)) d = r1; else { if (!bit(228 + st)) d = r2; else { d = r3; r3 = r2; } r2 = r1; }
r1 = r0; r0 = d; }
l = len(1333); st = st < 7 ? 8 : 11;
} else {
r3 = r2; r2 = r1; r1 = r0; l = len(819); st = st < 7 ? 7 : 10;
const ps = tree(432 + 64 * (l < 3 ? l : 3), 6);
if (ps < 4) r0 = ps; else {
const nd = (ps >> 1) - 1; r0 = (2 | (ps & 1)) * Math.pow(2, nd);
if (ps < 14) r0 += rtree(688 + r0 - ps, nd); else { let x = 0;
for (let i = 0; i < nd - 4; i++) { rg = rg >>> 1; let t = 0; if (cd >= rg) { cd -= rg; t = 1; }
x = x * 2 + t; norm(); }
r0 += x * 16 + rtree(803, 4); } } }
if (r0 >= op) bad();
for (l += 2; l > 0 && op < n; l--) { out[op] = out[op - r0 - 1]; op++; } }
return out; };
const unpack = (txt: string): Data => {
const s = txt.replace(/\s/g, ""), by: number[] = [];
let acc = 0, nb = 0;
for (let i = 0; i + 1 < s.length; i += 2) {
acc |= (unpackB91(s.charCodeAt(i)) + 91 * unpackB91(s.charCodeAt(i + 1))) << nb; nb += 13;
while (nb > 7) { by.push(acc & 255); acc >>>= 8; nb -= 8; } }
const u32 = (i: number) => (by[i] | by[i + 1] << 8 | by[i + 2] << 16) + by[i + 3] * 16777216;
const n = u32(0);
if (by.length < 14 || !(n > 1 && n <= 64000000 && n <= by.length * 1000)) {
throw new Error("Board data size is wrong"); }
const out = unlzma(by, 8, n);
let h = 2166136261, js = "";
for (let i = 0; i < n; i++) {
h = Math.imul(h ^ out[i], 16777619) >>> 0; js += String.fromCharCode(out[i]); }
if (h !== u32(4)) throw new Error("Board data check failed");
const d = JSON.parse(js) as Data;
for (const k in d.breakdowns) d.breakdowns[k].id = k;
return d; };
// Code part k starts with SEEN.push(k) and sets K[KEYS[k - 1]]. Data part k starts with k and the
// part count (2 digits each) and an 8-hex FNV-1a of those 4 digits + text. All checked before
// anything is unpacked.
const fnvS = (s: string): number => { let h = 2166136261;
for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619) >>> 0;
return h; };
const partErr = (): string => {
const got: number[] = SEEN.slice(), ofN = " of " + String(NPARTS);
for (const p of PARTS) {
if (!(/^\d{4}[0-9a-f]{8}/.test(p) && parseInt(p.slice(4, 12), 16) === fnvS(p.slice(0, 4)
+ p.slice(12)))) return "Part " + String(got.length + 1) + ofN + " looks damaged.";
if (Number(p.slice(2, 4)) !== NPARTS) return "The first part (part-00) looks damaged.";
got.push(Number(p.slice(0, 2))); }
for (let i = 0; i < got.length; i++) { const g = got[i], w = i + 1;
if (g === w) continue;
if (got.indexOf(g) < i) return "Part " + String(g) + ofN + " is there twice.";
if (!(g >= 1 && g <= NPARTS)) return "Part " + String(w) + ofN + " looks damaged.";
if (got.indexOf(w) > i) return "Part " + String(g) + " came before part " + String(w) + ".";
return "Part " + String(w) + ofN + " is missing."; }
for (let i = 0; i < SEEN.length && i < KEYS.length; i++) {
if (typeof K[KEYS[i]] !== "function") return "Part " + String(i + 1) + ofN + " looks damaged."; }
return got.length > NPARTS ? "There are more than " + String(NPARTS) + " parts." : ""; };
const DATA = {} as Data;
const PERR = partErr(), PBAD = "Board did not load: a part is damaged or out of order. "
+ "Publish the parts again.";
let READY = false,
LOAD_MSG = PERR ? PBAD + " " + PERR : "Board still loading - "
+ String(SEEN.length + PARTS.length) + " of " + String(NPARTS) + " parts";
if (!PERR && SEEN.length + PARTS.length === NPARTS) {
try { Object.assign(DATA, unpack(PARTS.map((p) => p.slice(12)).join(""))); READY = true; }
catch (e) { LOAD_MSG = PBAD; } }
"""
# Internal Page names only (never a Sheet/DATA field, CSS, DOM, React or grok/canvas name).
# _page_code() asserts none of these is a DATA type field or an attribute of a non-Page component.
PAGE_RENAME=(
"string boolean number CSSProperties DATA j x t fmtDisp mut brd fmtM acc selB ap close "
"togB mLink secCard topCloseRef fbId act dialogRef box numBtn figBtn bid stopA accSub ev "
"hitFb cards bdBox panelBox sub smM pri openFb ajm ln figB secH openFull filtered detBtn "
"boardRef tdN radLg blk elev val setSelB lbl activeReopened activeHeldTime setFullB "
"mRows thC tbl setFullId jMoneyTaxLbl idx dlg radMd compact actLink savedScroll uniqCols "
"unagreed prevFull list tp jr fullId cRows activeWeek telHref mapHref cbId card "
"shownCols openerRef cardBdBox activeTop openB jmMap fromC view tg taxLbl setPer ra on "
"ln1 laneCols ff colCards colBreakdown closeBtn clearAll brdStr togColB setView setLane "
"restore fullJob qx padM hitB detId dayTh toN showCb setPnlPer setCol roBids ps ms "
"moneyBids hitDet el cr colLbl closeFull cb stop snapBids showNums setCardB progBids "
"profBids hlValBtn hasFlags hasCosts costBids boardRow tap tCrew per onVal onDet ohPct "
"multi lnk idL haBtn gpN exLbl subFigB setOpen setJobB setColB mr hitFull chipBtn trk "
"toggle toC stl setQ qHdr pnlPer pOut ohBids jobBox jm ht how hlCard fs focs fil eyeOut "
"detLbl colBox allGst sl pBids lnTxt lfPct jBids fullB diffC cardB vis tgt inv abP abJ "
"ow oi ls jsfx hi dy cols colB rcv ohN jid hay ds cur cn ck bl tx sr si ri pn pi nt ni "
"fg cv ct ci bd tEx invTxt invMeta waitLine fmtH FOCUS_SEL FX NO_BTN HeldBox "
```
