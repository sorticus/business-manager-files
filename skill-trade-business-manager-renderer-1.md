**Skill split instructions.** Load only for a first-use write or rewrite of the board. Load all five renderer skills in full (`trade-business-manager-renderer-1` to `-renderer-5`, in order). Each holds one fenced `python` block: part N of `render_board.py`. One rule: a part is every line of its block (the lines between the line that opens the block and the line of three backticks that closes it), in order, each line followed by exactly one newline character; nothing added, nothing dropped, no fence lines. From the shell, write one file per part with a quoted heredoc so nothing is changed on the way: `cat > part-N.py <<'BM_RENDERER_PART_END'`, then the block's lines exactly, then a line `BM_RENDERER_PART_END` (that word is not in the code). If a part is too long for one command, write it in pieces that each end at a line end, the first with `>` and the rest with `>>`. Check every part with `wc -c` and `sha256sum` before joining: part-1.py 83,424 bytes `b3b6d13fb88e8d28a02b7a4e5a2e645c37d30b2923c4905345b00e15ef5848ba`; part-2.py 93,041 bytes `12aed5779c13211915111c843118d15af28f9e3e81dee20d5c8835bd94ce07c8`; part-3.py 93,075 bytes `aaf7bb8a0f709fb23b95e902029359979c2d442775b18054190a2c469653d573`; part-4.py 93,087 bytes `d9b638f067d00c6b1c6cb3c86fc430d1299e0ddc7133addff64a35f8e73dd083`; part-5.py 93,205 bytes `9da207c692cd8693cf4b7c5fa3bb0378270c4266ce17e966f7cfbdca9e948b2d`. A part that does not match is the one you mistyped: write that part again. Then `cat part-1.py part-2.py part-3.py part-4.py part-5.py > render_board.py` (455,832 bytes, SHA-256 `ad060bcfe31a8f0800ab91e5eed89dd4500dbb210da8e77b585d24e5cf4da030`) and run `python3 render_board.py --self-check`, which must print `4.43 ad060bcfe31a8f0800ab91e5eed89dd4500dbb210da8e77b585d24e5cf4da030`. Never edit a part or the file to make it match.

## Board renderer
Version: 4.43. SHA-256: `ad060bcfe31a8f0800ab91e5eed89dd4500dbb210da8e77b585d24e5cf4da030`.
On first use, write `render_board.py` to your working folder from the five renderer skills by the steps at the top of this skill (one file per part, each checked, then joined). Before each render, run `python3 render_board.py --self-check` and compare its reported version and SHA-256 with the values above. If missing or mismatched, rewrite `render_board.py` once from the five parts and re-run `--self-check`; on a second mismatch, send no image, give a plain text board from the same rules, and log a kit issue in Activity. `render_board.py` is a fixed template file: never edit or patch `render_board.py`, and never change the environment (no symlinks or installs) to make it run; to request board changes, log the issue in Activity, draft a de-identified example (no client name, address, or real-job dollar amounts unless the owner leaves them in), show the owner the recipient (the template maintainer) and exact text, and send only on the owner's yes. Log self-check, rewrite, crop or missing-browser issues in Activity/notes only — never in the owner reply unless asked about the board.
To render: export the Sheet tabs to a folder, each tab's read_range CSV text saved exactly as returned (required: Settings -> `settings.csv`, Jobs -> `jobs.csv`, Columns -> `columns.csv`, Waiting -> `waiting.csv`, Clients -> `clients.csv`, Quotes -> `quotes.csv`, Quote lines -> `quote-lines.csv`, Invoices -> `invoices.csv`, Payments -> `payments.csv`, Drafts -> `drafts.csv`, Captures -> `captures.csv`; whenever the Sheet has the tab: Connections -> `connections.csv`, Payment allocations -> `payment-allocations.csv`, People -> `people.csv`, Timesheets -> `timesheets.csv`, Receipts -> `receipts.csv`, Receipt allocations -> `receipt-allocations.csv`, Money snapshot -> `money-snapshot.csv`, Visits -> `visits.csv`, Activity -> `activity.csv`, Reminders -> `reminders.csv`, Price book -> `price-book.csv`, Lessons -> `lessons.csv`, Bill payments -> `bill-payments.csv`, Retention -> `retention.csv`), run `python3 render_board.py --check-sheet-dir <folder>` until it ends `SHEET CHECK: OK`, then run `python3 render_board.py --sheet-dir <folder> --as-of "YYYY-MM-DD HH:MM" --out <out>` (date-only `--as-of YYYY-MM-DD` defaults to 6:15am; render the owner's board only, because crew do not get a board). It writes `board-<as-of>.html` (stacked phone-width overview backup), `board-<as-of>.txt` (quote progress and counts from this file so chat, the picture board and the Page agree), `board-<as-of>.json` and `board-<as-of>.canvas.tsx` (the horizontal single-row dashboard Page source with compact card faces, keyboard- and touch-friendly Details button with accessible open/closed state and reachable bottom Hide button, in-place expand for full detail, Full details overlay on the same Page (with top/bottom Close, Escape, focus and scroll return, and cumulative counted hours/labour from People and Timesheets when present), validated documented job-app links ("Open in ServiceM8", "Open in simPRO", "Open in Jobber") or plain job-app references at the bottom of cards and full details (tap never toggles the card; never invent a Tradify URL), tappable phone/email/address and permission-checked Job files link inside expanded cards, archived Done jobs hidden, and every figure including hours and labour tappable to open its verified breakdown: publish the one Board Page from `board-<as-of>.publish/` as below, using the stored canvas id; never paste the whole `canvas.tsx`), and `board-<as-of>.png` if `chromium`, `chromium-browser`, `google-chrome` or `google-chrome-stable` is on PATH. If Python or file write is unavailable, give the text board from the same rules.
Compact Board Page: only the Page source is compact; nothing is lost in the board behind it. The board JSON, HTML, TXT and PNG stay complete and unchanged, and the Page unpacks its packed data at load into the board JSON object, less only what the Page never shows (the text and HTML board's footnote numbers, each breakdown's check figure and the picture board's crop note; each breakdown's id is put back from its key), plus a light record of each paid-and-done job the window takes off the columns. `board-<as-of>.canvas.tsx` is minified strict TypeScript (imports only from "grok/canvas", no network, no form), about 110,000 B for 14 jobs (hard max 110,000 B). Tabbed Page: top tabs and sub-tabs are view state inside the same Page code; tab map and rules in `## Board Page tabs` (reference-2); publish steps unchanged. Busy board: the board columns show only the Paid & Done jobs finished in the last 30 days, 15 at most, most recent first (one that needs action always stays); the rest are one line in that column with their count and paid total ("Open the list" goes to Other > Records), pointing to the full text board and board JSON, which still list every job. Whole year: each job taken off the columns keeps a light record on the Page (dates, visits, quotes, invoices, credit notes, payments, hours, costs), so Finance, Other and every Calendar month show the whole year. Active jobs are never windowed. Size guard `PAGE_CAP_BYTES = 250000`: over it, the Page, in order and only as far as needed, takes the paid-and-done jobs still on the columns off them (oldest finished first; light record kept), then rolls the oldest finishing months' light records into month totals (each rolled-up line names its month and what it holds and opens its total; every total still adds up), then cuts breakdown lines, then the long details of other jobs (oldest stage entered first), says so plainly at the top (and in that column or job view) and points to the full text board and board JSON. It never leaves out or cuts a job that needs action and never drops an active job; offer the rest from the text board when asked. Publish (the same steps as in reference-2 > Board display, so routine refreshes never load these renderer parts): publish `board-<as-of>.publish/`, never the whole `board-<as-of>.canvas.tsx`. Paste each file's verbatim contents inline as the call's text; never pass a file path or a `$file` reference, never retype or shorten. Strictly in order: (1) WriteCanvas with `part-00.tsx` (at most 50,000 B; it holds `const PARTS: string[] = [/*PARTS*/];` and a `/*CODE*/` marker). The first time this creates the Page; store its id in Settings `board_page_id`. Later, overwrite that same Page. (2) For `part-01.txt`, `part-02.txt`, ... every `part-NN.txt` in order up to the last one (each at most 20,000 B; there can be 10 or more on a busy board), run one EditCanvas on that Page: old text = the marker the part file ends with (`/*CODE*/` or `/*PARTS*/`), new text = the whole part file. Every step compiles. Until all parts are in, the Page shows one line, "Board still loading - N of M parts". Fallback if `part-00.tsx` is too big to paste in one call: do step 1 from `part-00-split/` (pieces of at most 10,000 B): WriteCanvas with `piece-01.tsx` (the Page, titled "{business_name} board", shows "{business_name} board still loading - page code"), then in order one EditCanvas per middle piece with old text `//*/` and new text = the whole piece, then one EditCanvas for the last piece with old text = the whole of `last-old-text.txt` and new text = the whole last piece; every step compiles, and the result is `part-00.tsx` plus one comment line; then step 2. Each code part starts with its number and each data part with its number, the part count and a checksum, so a damaged, mistyped, missing, repeated or out-of-order part quickly shows (never hangs) "Board did not load: a part is damaged or out of order. Publish the parts again." with the bad part named (for example "Part 4 came before part 3."); a typo that breaks the code fails that step's compile instead. Either way, publish again from step 1. Then verify: ReadCanvas the Page to a file and run `python3 render_board.py --verify-page <file> --publish board-<as-of>.publish`; it must say IDENTICAL before you share the link (`--assemble board-<as-of>.publish` prints the size and SHA-256 the finished Page will have). After a stop, to refresh in place and for the data-only refresh, follow reference-3 > Board steps.

```python
"""Business Manager board renderer (stdlib only, read-only kit file)."""
import argparse,csv,datetime as dt,hashlib,html,json,re,shutil,struct
import subprocess as sp,sys
from decimal import Decimal as D,InvalidOperation,ROUND_HALF_UP,getcontext
from pathlib import Path
from urllib.parse import quote as uquote,unquote as uunquote,urlsplit
getcontext().rounding=ROUND_HALF_UP
RENDERER_VERSION = "4.43"
DEFAULT_TIME="6:15am"
PHOTO_CAP_H=16000
TABS={
"jobs":("job_id","job_id column status not_needed open_checks next_step",
"active archived lost"),
"columns":("","name order lane active",""),
"waiting":("wait_id","wait_id job_id wait expected_by status who last_asked","open cleared"),
"quotes":("quote_id","quote_id job_id status cold_on",
"draft sent accepted lost expired superseded"),
"invoices":("invoice_id","invoice_id job_id status due_date total_inc_gst",
"draft sent paid cancelled dropped"),
"payments":("","payment_id invoice_id amount_inc_gst received_on",""),
"drafts":("draft_id","draft_id kind ref job_id status step due sent_on",
"Waiting for your yes|queued (after hours)|held (away)|approved|sent|cancelled|dropped|skipped"),
}
WDAYS={"monday":0,"mon":0,"tuesday":1,"tue":1,"wednesday":2,"wed":2,
"thursday":3,"thu":3,"friday":4,"fri":4,"saturday":5,"sat":5,
"sunday":6,"sun":6}
CSS=(
"body{margin:0 auto;max-width:560px;padding:10px;background:#f4efe6;"
"font:12px/1.35 sans-serif;color:#222}"
"header,.f{display:flex;justify-content:space-between;align-items:center;gap:4px}"
".m{color:#665e53}.sm{font-size:11px;color:#4a433a}"
".s,.c{background:#fff;border:1px solid #dfd7c9;border-radius:4px;padding:6px;margin:0 0 6px}"
".ov{background:#eef4fb;border:1px solid #90b4dc;color:#1b4370;border-radius:4px;"
"padding:5px 8px;margin:6px 0;font-size:11px}"
".srcs{display:flex;flex-wrap:wrap;gap:4px 10px;margin:4px 0;font-size:11px}"
".hl{display:flex;flex-wrap:wrap;gap:6px;margin:6px 0}"
".hb{flex:1 1 120px;background:#fff;border:1px solid #dfd7c9;border-radius:4px;padding:5px 8px}"
".ts{display:flex;flex-wrap:wrap;gap:5px;margin-top:4px}"
".t{background:#f8f5ef;padding:2px 6px;border-radius:3px}"
".on{background:#fff4e5;border:1px solid #d98a2b}"
".wk{display:flex;flex-direction:column;gap:3px;margin-top:4px}"
".bd{display:flex;flex-direction:column;gap:8px;padding-bottom:8px}"
".col{width:100%;box-sizing:border-box;background:#ebe4d7;border-radius:6px;padding:6px}"
".pd{border-left:4px solid #2e7d32}.ey{border-left:4px solid #d98a2b}"
".ln1{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}"
".ln1f{flex:1;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}"
".nw{flex-shrink:0;white-space:nowrap}"
".fl{display:flex;flex-wrap:wrap;gap:3px;margin:3px 0}"
".bar{height:4px;background:#e6dfd3;margin:3px 0 0}.bar i{display:block;height:100%;"
"background:#2b6cb0}.od{color:#b71c1c;font-weight:700}.ok{color:#2e7d32;font-weight:700}"
".bg{display:inline-block;padding:1px 5px;border-radius:3px;font-size:10px;font-weight:700}"
".bw{background:#fff4e5;color:#8a4b00;border:1px solid #d98a2b}"
".br{background:#fdecea;color:#b71c1c;border:1px solid #e57373}"
".mo{background:#f0ece4;color:#222;border:1px solid #cfc6b6}"
".mp{background:#e8f5e9;color:#1b5e20;border:1px solid #a5d6a7}"
".co{background:#6d28d9;color:#fff;border:1px solid #5b21b6}"
".ref{font-size:9px;color:#1d4ed8;font-weight:700}"
".why{color:#3d352d;font-style:italic;margin:2px 0}"
".blk{margin:3px 0;padding-top:3px;border-top:1px solid #efe9dd}"
".bds,.det{margin-top:10px}.dg{display:flex;flex-direction:column;gap:8px;margin-top:6px}"
".bdx,.jd{width:100%;box-sizing:border-box;background:#fff;border:1px solid #dfd7c9;"
"border-radius:4px;padding:7px}"
".tot{margin-top:3px;padding-top:3px;border-top:1px solid #efe9dd;font-weight:700}"
".unv{background:#fdecea;border:2px solid #b71c1c;color:#7f1d1d;border-radius:4px;"
"padding:8px;margin:6px 0}"
".chk{background:#fff3cd;padding:6px;margin-top:6px}"
".hap{margin-top:4px;padding-top:3px;border-top:1px solid #efe9dd;font-size:11px}"
".fdh{font-size:11px;font-weight:700;color:#4a433a;text-transform:uppercase;"
"letter-spacing:.03em;margin-bottom:3px}"
"a{color:#1d4ed8;text-decoration:underline}"
)
e=lambda v:html.escape(str(v or ""),quote=True)
_REF_YR=None
fd=lambda d:d.strftime("%a %-d %b %Y")if d else ""
def fds(d,yr=None):
 if not d:return ""
 cy=yr if yr is not None else(_REF_YR if _REF_YR is not None else dt.date.today().year)
 return fd(d)if d.year!=cy else d.strftime("%a %-d %b")
fm=lambda v:f"-${abs(v):,.2f}" if v<0 else f"${v:,.2f}"
lc=lambda d,k:(d.get(k)or "").lower()
stg=lambda v:{p.split(":",1)[0].strip().lower()for p in(v or "").split(";")if p.strip()}
sha256_self=lambda:hashlib.sha256(Path(__file__).read_bytes()).hexdigest()
ms=lambda v:f"{v:.2f}" if isinstance(v,D)else str(v or "0.00")
plur=lambda n,w:f"{n} {w}"+("" if n==1 else "s")
rf=lambda n:f"<sup class=ref>[{n}]</sup>"
MLBLS=("","January","February","March","April","May","June",
"July","August","September","October","November","December")
def per_lbl(p):
 if re.match(r"^20\d{2}-(0[1-9]|1[0-2])$",p or ""):
  return f"{MLBLS[int(p[5:7])]} {p[:4]}"
 return p or ""
def fms(s):
 if str(s or "").startswith("Unverified"):return str(s)
 d=dec(s)
 return fm(d)if d is not None else f"${s}"
def fmd(s):
 d=s if isinstance(s,D)else dec(s)
 if d is None:return f"${s}"
 a=abs(d)
 w=a==a.to_integral_value()
 return("-$" if d<0 else "$")+(f"{a:,.0f}" if w else f"{a:,.2f}")
def dec_strict(v):
 s=(v or "").strip().replace("$","").replace(",","")
 if not s:return None
 try:x=D(s)
 except InvalidOperation:return None
 return x if x.is_finite()else None
def fmt_hrs(v):
 d=v if isinstance(v,D)else dec(v)
 if d is None:return ""
 s=f"{d.quantize(D('0.01')):f}"
 if "." in s:s=s.rstrip("0").rstrip(".")
 return f"{s} h"
def est_photo_h(n_cols,n_jobs,n_bds):
 return n_cols*60+n_jobs*165+n_bds*120+n_jobs*320+800
def crop_mark(h_px):
 return(f"Image overview capped at {h_px}px height; "
 "use the text board or Board Page for the rest.")if h_px else ""
def fmt_hm(h,m):
 return f"{h%12 or 12}:{m:02d}{'am' if h<12 else 'pm'}"
def pd(v):
 try:return dt.date.fromisoformat((v or "").strip()[:10])
 except ValueError:return None
def _parse_dt_obj(v):
 s=(v or "").strip()
 d=pd(s)
 if not d:return None
 m=re.search(r"[T\s](\d{1,2}):(\d{2})(?:\s*(am|pm))?",s,re.I)
 if not m:return None
 hr,mn,ap=int(m.group(1)),int(m.group(2)),(m.group(3)or "").lower()
 if ap=="pm" and hr<12:hr+=12
 elif ap=="am" and hr==12:hr=0
 return dt.datetime(d.year,d.month,d.day,hr,mn)if(0<=hr<=23 and 0<=mn<=59)else None
def parse_dt_val(v):
 o=_parse_dt_obj(v)
 return(o.date(),fmt_hm(o.hour,o.minute))if o else(pd(v),"")
def parse_as_of(v):
 if isinstance(v,dt.datetime):return v.date(),fmt_hm(v.hour,v.minute)
 if isinstance(v,dt.date):return v,DEFAULT_TIME
 d,tm=parse_dt_val(str(v or ""))
 return d,(tm or DEFAULT_TIME)
def dec(v):
 s=(v or "").strip().replace("$","").replace(",","")
 try:x=D(s)if s else D(0)
 except InvalidOperation:return None
 return x if x.is_finite()else None
def short_title(ti,lim=28):
 s=(ti or "").strip()
 if "," in s and s.split(",",1)[0].strip():s=s.split(",",1)[0].strip()
 if len(s)>24 and " and " in s:
  p=s.split(" and ",1)[0].strip()
  if len(p)>=10:s=p
 if len(s)<=lim:return s
 cut=s[:lim-3].rsplit(" ",1)[0].strip()
 return(cut if len(cut)>=10 else s[:lim-3].strip())+"..."
def read_tab(sdir,name,chk):
 fn,spec=f"{name}.csv",TABS.get(name)
 p=sdir/fn
 if not p.exists():
  alt=sdir/f"{name.replace('-','_')}.csv"
  if not spec and alt.exists():p=alt
  else:
   if spec:chk.append(f"Missing file: {fn}")
   return[]
 with open(p,newline="",encoding="utf-8-sig")as f:
  rd=csv.DictReader(f)
  hdr=list(rd.fieldnames or[])
  rows=[{k:(v or "").strip()for k,v in r.items()if k}for r in rd
  if not(hdr and(r.get(hdr[0])or "").strip().startswith("SAMPLE"))]
 if spec:
  idc,req,vs=spec
  miss=[c for c in req.split()if c not in hdr]
  if miss:chk.append(f"Missing columns in {fn}: {', '.join(miss)}")
  if vs:
   val=set(vs.split("|")if "|" in vs else vs.split())
   for r in rows:
    if r.get("status")and r["status"]not in val:
     if name=="invoices" and is_credit(r)and lc(r,"status")=="issued":continue
     chk.append(f"{name.title()} {r.get(idc)or '?'}: unknown status '{r['status']}'")
 return rows
FIN_RE=re.compile(
r"(?:finished_on|actual_finish|actual finish)\s*[:=]\s*(\d{4}-\d{2}-\d{2})",re.I)
SREF_RE=re.compile(r"source_ref\s*[:=]\s*([^\s;,]+)",re.I)
MATCH_RE=re.compile(
r"(?:owner\s+(?:said|matched|confirmed)[^;\n]*|matched\s+to)\s+([A-Za-z0-9_.-]+)",re.I)
ROW_ID_RE=re.compile(r"(?:invoice_)?row_id\s*[:=]\s*([A-Za-z0-9_.-]+)",re.I)
CREDFOR_RE=re.compile(r"credit_for\s*[:=]\s*([A-Za-z0-9_.-]+)",re.I)
ZERO_OK_RE=re.compile(r"(?:confirmed\s+(?:zero|\$?0)|zero[\s_-]close\s+confirmed)",re.I)
PARKED_RE=re.compile(r"\b(?:unmatched|parked)\b",re.I)
INT_NOTE_RE=re.compile(
r"(?:invoice_row_id|row_id|credit_for|source_ref|issue_key|asked_q|dup_resolved|allocations"
r"|shown_hash|shown_at|refund_credit_hold|refund_credit_decision)\s*[:=]\s*[^\s;,]+",re.I)
BOT_NOTE_RE=re.compile(
r"(?:^|[;\n])\s*(?:(?!drive_folder_url\b)[a-z][a-z0-9]*(?:_[a-z0-9]+)+\s*[:=][^;\n]*"
r"|chase\s*[:=]\s*(?:on|plan|dispute|held|in dispute|disputed|payment[ _]?plan"
r"|hold(?: reminders)?|paused)(?=\s*(?:[;\n]|$)))",re.I)
ALLOCS_RE=re.compile(r"allocations\s*[:=]\s*([^\s;,]+)",re.I)
DUP_SEP_RE=re.compile(r"dup_resolved\s*[:=]\s*separate[-_]?(\d+)",re.I)
RCH_RE=re.compile(r"refund_credit_hold\s*[:=]\s*pending\b",re.I)
RCD_RE=re.compile(r"refund_credit_decision\s*[:=]\s*(?:credited|leave_owing)\b",re.I)
REFFOR_RE=re.compile(r"refund_for\s*[:=]\s*([^\s;,]+)",re.I)
PRIV_RE=re.compile(
r"(\[private\][^\n]*|private\s*:[^\n]*|\bBSB\s*\d{3}[-\s]?\d{3}\b"
r"|\b(?:password|passcode|api[_\s]?key|secret|token)\s*[:=]\s*\S+)",re.I)
REDACT_RE=re.compile(
r"(\[private\][^\n]*|\bBSB\s*\d{3}[-\s]?\d{3}\b"
r"|\b(?:password|passcode|api[_\s]?key|secret|token)\s*[:=]\s*\S+)",re.I)
ARCH_RE=re.compile(
r"(?:board_archived|archived_from_board)\s*[:=]\s*(?:yes|true|1)"
r"|\[archived(?:\s+off\s+board)?\]",re.I)
VISIT_NT_RE=re.compile(
r"visit\s*:\s*([^|;\n]+)\|([^|;\n]+)\|([^|;\n]+)\|([^|;\n]+)\|([^|;\n]*)\|([^|;\n]+)"
r"(?:\|([^|;\n]*)\|([^|;\n]*))?",re.I)
VPURP={"measure":"Measure-up","work":"Work","other":"Site visit"}
STAGE_ENT_RE=re.compile(r"(?:^|[;\n])\s*stage_entered_on\s*[:=]\s*(\d{4}-\d{2}-\d{2})\b",re.I)
CREW_NOTE_RE=re.compile(r"(?:^|[;\n])\s*crew_note\s*[:=]\s*([^\n;]+)",re.I)
CREW_NOTE_BLK_RE=re.compile(
 r"(?:^|\r?\n)\s*\[Crew note\]\s*\r?\n(.*?)\r?\n\s*\[/Crew note\]\s*(?=\r?\n|$)",re.I|re.S)
VAGUE_NS=frozenset(("none","n/a","na","tbc","tbd","later","check later","check in",
"check in later","follow up","follow up later","wait","waiting","review","pending",
"see notes","update later","to be confirmed","to be decided"))
FILES_URL_RE=re.compile(
r"(?:drive_folder_url|job_files|drive_folder)\s*[:=]\s*(https://[^\s;,\"'<>]+)",re.I)
URL_SECRET_RE=re.compile(
r"(?:token|secret|password|passcode|api_?key|pay_?link|payment_?details|auth)=",re.I)
DRAFT_WORDS=("draft","unsent","not sent","review","hold","cancel",
"void","pending","blocked")
BLK_WORDS=("no pay link","payment details","no abn","missing abn","blank abn",
"blocked","cannot send","can't send","not ready","must-fill","missing payment")
def is_archived(job):
 if lc(job,"status")!="active":return True
 return is_board_archived(job)
def is_callout_job(job):
 ln=(job.get("lane")or "main").strip().lower()
 ct=(job.get("card_type")or job.get("cardType")or "").strip().lower()
 return(ln not in("","main"))or ct in("call-out","call out","callout")
# Lost jobs stay off active columns (kept in lostJobs); no-charge and bad-debt markers.
LOST_RE=re.compile(r"\bmarked lost:\s*(.+)$")
NO_CHARGE_RE=re.compile(r"(?:^|;)\s*[^:;]*:\s*no charge\b\s*-?\s*([^;]*)",re.I)
LINKED_RE=re.compile(r"\s*\(linked to ([^)]+)\)\s*$")
WO_RE=re.compile(r"^\s*bad debt written off\b\s*[-:]?\s*",re.I)
def _lost_jobs(sdir,t,chk):
 lost=[j for j in t["jobs"]if lc(j,"status")=="lost" and j.get("job_id")]
 if not lost:return[]
 why={}
 for a in read_tab(sdir,"activity",chk):
  m=LOST_RE.search(a.get("what")or "")
  if a.get("kind")=="job_lost" and m:why[(a["what"].split()or[""])[0]]=(m.group(1),pd(a.get("at")))
 rid={i.get("row_id")or i.get("invoice_id"):i.get("invoice_id")for i in t["invoices"]}
 out=[]
 for j in lost:
  jid=j["job_id"];r,ld=why.get(jid,("",None))
  qs={}
  for q in t["quotes"]:
   if q.get("job_id")==jid:qs[q.get("quote_id")]=q
  qo=[{"id":q.get("quote_id",""),"version":q.get("version",""),"status":q.get("status",""),
  "total":ms(dec(q.get("total_inc_gst"))or D(0)),"sentOn":fd(pd(q.get("sent_on"))),
  "reason":q.get("reasons")or ""}for q in qs.values()]
  io=[];cr=pdn=D(0)
  for i in t["invoices"]:
   if i.get("job_id")!=jid:continue
   c=is_credit(i);tot=dec(i.get("total_inc_gst"))or D(0);cr+=tot if c else 0
   cf=_credit_for(i)if c else ""
   io.append({"id":i.get("invoice_id",""),"kind":i.get("kind",""),"status":i.get("status",""),
   "total":ms(tot),"paid":ms(dec(i.get("paid_inc_gst"))or D(0)),
   "owing":ms(dec(i.get("owing_inc_gst"))or D(0)),"isCredit":c,"creditFor":rid.get(cf,cf),
   "sentOn":fd(pd(i.get("sent_on")))})
  po=[]
  for p in t["payments"]:
   if p.get("job_id")!=jid:continue
   a=dec(p.get("amount_inc_gst"))or D(0);pdn+=a
   po.append({"id":p.get("payment_id",""),"invoiceId":p.get("invoice_id",""),"amount":ms(a),
   "receivedOn":fd(pd(p.get("received_on")))})
  got=sum((dec(p["amount"])for p in po if dec(p["amount"])>0),D(0))
  bk=sum((dec(p["amount"])for p in po if dec(p["amount"])<0),D(0))
  ow=sum((dec(i["owing"])for i in io if not i["isCredit"]),D(0))
  mn=[f"received {fm(got)}"]if got else[]
  mn+=[f"refunded {fm(-bk)}"]if bk else[]
  mn+=[f"credit notes {fm(cr)}"]if cr else[]
  mn+=[f"still owing {fm(ow)}"]if ow else[]
  kept=(f"{fm(pdn)} kept"if pdn>0 else "nothing kept")if got else ""
  out.append((ld or pd(j.get("updated"))or dt.date.min,jid,{"id":jid,
  "client":j.get("client_name")or "Unknown client",
  "title":j.get("title")or jid,"shortTitle":short_title(j.get("title")or jid),
  "lane":j.get("lane")or "main","column":j.get("column")or "","cardType":j.get("card_type")or "",
  "isCallout":is_callout_job(j),
  "lostOn":fd(ld or pd(j.get("updated"))),"reason":r or(j.get("notes")or "").strip(),
  "quotes":qo,"invoices":io,"payments":po,
  "money":{"received":ms(got),"refunded":ms(-bk),"credited":ms(cr),"net":ms(pdn),"owing":ms(ow)},
  "moneyLine":", ".join(mn+([kept]if kept else[]))or "No money taken"}))
 return[x[2]for x in sorted(out,reverse=True,key=lambda x:x[:2])]
# Business reminders (Reminders tab).
REM_KIND={"tax":"Tax","super":"Super","licence":"Licence","insurance":"Insurance","rego":"Rego",
"bill":"Bill","retention":"Retention"}
def _reminders(sdir,chk,as_of,ms_rows):
 if not(sdir/"reminders.csv").exists():return[]
 paid={r.get("line_id")for r in ms_rows if lc(r,"basis")=="cash"}
 out=[]
 for r in read_tab(sdir,"reminders",chk):
  rid,d=r.get("reminder_id")or "",pd(r.get("due_on"))
  if not rid:continue
  if not d:
   chk.append(f"Reminder {rid}: no due date");continue
  bl=r.get("bill_line_id")or ""
  done=lc(r,"status")=="done" or bl in paid
  rd=int(r["remind_days"])if(r.get("remind_days")or "").isdigit()else 14
  n,a=(d-as_of).days,dec(r.get("amount"))
  dl=("done"+(f" {fds(pd(r.get('done_on')))}" if pd(r.get("done_on"))else "")if done else
  f"{plur(-n,'day')} overdue" if n<0 else "today" if n==0 else f"in {plur(n,'day')}")
  out.append({"id":rid,"what":r.get("what")or rid,"kind":REM_KIND.get(lc(r,"kind"),"Reminder"),
  "due":fd(d),"dueIso":d.isoformat(),"days":n,"when":dl,"done":done,
  "soon":not done and 0<=n<=rd,"overdue":not done and n<0,
  **({"amount":ms(a),"bill":f"bill:{bl}"}if a and bl and not done else{"amount":ms(a)}if a else{}),
  **({"repeats":r["repeats"]}if r.get("repeats")else{})})
 return sorted(out,key=lambda x:(x["done"],x["dueIso"],x["what"]))
def _rem_page(rems):
 """The Page's reminders: the Home line (the next one due, and how many are overdue; every one is
 on Finance > Money) and each reminder as a Calendar item."""
 op=[x for x in rems if not x["done"]];r0=(op or[{}])[0];B=" \u00b7 "
 od=sum(1 for x in op if x["overdue"])
 return{**({"ti":f"Reminders{f' ({od} overdue)' if od else ''}: {r0['what']} due "
 f"{re.sub(r' 20[0-9][0-9]$','',r0['due'])} ({r0['when']})"
 +(f"{B}+{len(op)-1} more on Finance > Money" if len(op)>1 else "")}if op else{}),
 "cal":[{"k":"rm"+x["id"],"ti":f"Reminder: {x['what']} due",
 "de":x["kind"]+(f"{B}{fms(x['amount'])}"
 if x.get("amount")else "")+(f"{B}{x['when']}" if x["done"]else ""),"dt":x["dueIso"],
 **({"bad":"1"}if x["overdue"]else{})}for x in rems]}
def _rem_rows(rems):
 """Finance > Money, Business reminders: every reminder, open ones first; an amount opens its
 bill."""
 return[{"k":"rm"+x["id"],"ti":f"{x['kind']}: {x['what']}","de":f"Due {x['due']}, {x['when']}"
 +(f" | repeats {x['repeats']}" if x.get("repeats")else ""),
 **({"am":fms(x["amount"]),"mo":x["amount"],"bdId":x["bill"]}if x.get("bill")else{}),
 **({"bad":"Overdue"}if x["overdue"]else{})}for x in rems]
# Price book changes from Activity lesson_saved rows.
PB_RATE=r"\$[\d,.]+(?:/[^()$]+?)?(?: (?:ex GST|\(No GST charged\)))?"
PB_SAVED_RE=re.compile(rf"^Saved (L-\d+)/(\S+): (.+?) ({PB_RATE})(?: \(was ({PB_RATE})\))?$")
def _pb_rate(x):return re.sub(r" (?:ex GST|\(No GST charged\))$","",x or "")
def _pb_changes(sdir,chk,acts):
 pb={r.get("price_book_id"):r for r in read_tab(sdir,"price-book",chk)}
 les={r.get("lesson_id"):r for r in read_tab(sdir,"lessons",chk)}
 out=[]
 for a in acts:
  m=PB_SAVED_RE.match(a.get("what")or "")if a.get("kind")=="lesson_saved" else None
  if not m:continue
  lid,pid,item,new,old=m.groups();ln,pr=les.get(lid)or{},pb.get(pid)or{}
  dd=pd(a.get("at"))
  out.append({"k":lid,"ti":item,"am":_pb_rate(new),"de":" | ".join(x for x in(
  ("ex GST" if new.endswith(" ex GST")else ""),(f"was {_pb_rate(old)}" if old else "new rate"),
  f"changed {fds(dd)}" if dd else "",
  ln.get("came_from")or pr.get("how_known")or "",f"{pid}, lesson {lid}"
  +(f" ({ln['status']})" if ln.get("status")else ""))if x)})
 return out
def safe_files_url(raw):
 u=(raw or "").strip()
 if not u or not u.lower().startswith("https://"):return ""
 if any(ch.isspace()for ch in u)or URL_SECRET_RE.search(u):return ""
 return u
def job_files_url(job,chk=None):
 raw=(job.get("drive_folder_url")or "").strip()
 if raw:
  u=safe_files_url(raw)
  if u:return u
  if chk is not None:
   chk.append(f"Jobs {job.get('job_id')or '?'}: ignored unsafe Job files link")
  return ""
 m=FILES_URL_RE.search(job.get("notes")or "")
 return safe_files_url(m.group(1))if m else ""
def is_fin(job,as_of):
 d=pd(job.get("finished_on"))
 if d and(not as_of or d<=as_of):return True
 if "finished_on" not in job:
  for k in("progress_note","notes"):
   m=FIN_RE.search(job.get(k)or "")
   if m:
    fd_act=pd(m.group(1))
    if fd_act and(not as_of or fd_act<=as_of):return True
 return lc(job,"column")=="done" or lc(job,"stage_key")=="done"
def stage_for(col_name,lcols,job=None):
 cn=(col_name or "").strip().lower()
 for c in lcols:
  if cn and lc(c,"name")==cn:return lc(c,"stage_key")or cn
 if job and lc(job,"column")==cn and lc(job,"stage_key"):
  return lc(job,"stage_key")
 for c in lcols:
  if cn and lc(c,"stage_key")==cn:return cn
 return cn
def progress_info(job,lcols,col=None,as_of=None):
 nn,oc=stg(job.get("not_needed")),stg(job.get("open_checks"))
 hit=lambda c,s:lc(c,"name")in s or lc(c,"stage_key")in s
 step=lambda c:(c.get("counts_as_step")or "yes").lower()!="no"
 app=[c for c in lcols if step(c)and not hit(c,nn)]
 m=len(app)
 cn=(col or job.get("column","")).lower()
 ck="" if col else lc(job,"stage_key")
 idx=next((i for i,c in enumerate(lcols)if(cn and lc(c,"name")==cn)
 or(ck and lc(c,"stage_key")==ck)),-1)
 done=is_fin(job,as_of)
 fin=[]if idx<0 else[c for c in lcols[:idx+done]if step(c)and not hit(c,nn)]
 dsteps=[c["name"]for c in fin if not hit(c,oc)]
 n=len(dsteps)
 if m and n>=m and any(hit(c,oc)for c in app):
  n=m-1
  dsteps=dsteps[:n]
 dset=set(dsteps)
 rem=[(c["name"],"Open check" if hit(c,oc)else "Not yet done")
 for c in app if c["name"]not in dset]
 skip=[c["name"]for c in lcols if step(c)and hit(c,nn)]
 return n,m,(round(n/m*100)if m else 0),done,dsteps,rem,skip
def progress(job,lcols,col=None,as_of=None):
 return progress_info(job,lcols,col,as_of)[:4]
def _cdl(r,a):
 x=dec_strict(str(a or ""))
 return f"Credit note {r}{f' {fm(abs(x))}' if x is not None else ''} waiting for your yes"
def _crd(d,ibi):
 v=_dinv(d,ibi)
 return _cdl(d.get("ref")or d.get("draft_id")or "",
 d.get("amount_inc_gst")or(v and v.get("total_inc_gst")))
def inv_state(inv,paid_amt=D(0)):
 st=(inv.get("status")or "").strip()
 stl=st.lower()
 if stl=="draft":return "draft"
 if stl in("cancelled","dropped"):return "cancelled"
 if stl in("sent","paid")or(is_credit(inv)and stl=="issued"):return "live"
 if any(w in stl for w in DRAFT_WORDS):return "review"
 if pd(inv.get("sent_on"))and(stl.startswith("sent")or stl.startswith("paid")):
  return "live"
 if paid_amt>0 and stl.startswith("paid"):return "live"
 return "review"
def is_progress(inv):
 return(inv.get("kind")or "").strip().lower()in(
 "progress","progress claim","progress_claim","claim")
def is_credit(inv):
 k=(inv.get("kind")or "").strip().lower()
 if k in("credit","credit_note","credit note","creditnote","refund","reversal"):
  return True
 t=dec(inv.get("total_inc_gst"))
 return t is not None and t<0
def is_final(inv,paid_amt=D(0),q_dec=None):
 if inv_state(inv,paid_amt)!="live" or is_credit(inv):return False
 k=(inv.get("kind")or "").strip().lower()
 if k in("final","final invoice","final_invoice","full","full_value",
 "full value","full-value","balance"):
  return True
 if k=="invoice":
  t=dec(inv.get("total_inc_gst"))
  return True if(q_dec is None or q_dec<=0 or(t is not None and t>=q_dec))else False
 return False
def money_col(job,lcols,sl,ipd,col,as_of=None,unv=False,credited=False,unv_paid=False,
bad_fin=False,pend_ref=False,q_dec=None,closed=False):
 find=lambda k:next((c.get("name")for c in lcols
 if lc(c,"stage_key")==k or lc(c,"name")==k),"")
 inv,pdc,dn,uw=(find(k)for k in("invoiced","paid","done","underway"))
 fin,oc=is_fin(job,as_of),bool((job.get("open_checks")or "").strip())
 if unv:
  if unv_paid and fin and dn and not(oc and pdc):return dn
  if unv_paid and pdc:return pdc
  return col
 if not(inv or pdc):return col
 if bad_fin:return inv or col
 if pend_ref:return col
 if closed:return dn if(fin and dn)else col
 if credited:
  if stage_for(col,lcols,job)in("paid","done"):return inv or uw or col
  return inv or col
 final=any(is_final(r[0],r[2],q_dec)for r in sl)
 if final and ipd and fin and dn and not(oc and pdc):return dn
 if final and ipd and pdc:return pdc
 if final and inv:return inv
 if fin and uw:return uw
 return col
def clean_txt(v):
 s=VISIT_NT_RE.sub("",v or "")
 s=s.replace("pay_" "link","pay link").replace("payment_" "details",
 "payment details")
 s=REDACT_RE.sub("[redacted private detail]",s)
 return re.sub(r"\s{2,}"," ",s).strip(" ;,")
def _clean_owner_notes(v,is_refund=False):
 s=(v or "").strip()
 if not s:return ""
 rf_m=REFFOR_RE.search(s)
 rf_lbl=f"Refund of {rf_m.group(1)}" if rf_m else("Refund" if is_refund else "")
 s=REFFOR_RE.sub("",s)
 s,rc=_strip_bot_notes(s)
 s=INT_NOTE_RE.sub("",s)
 s=re.sub(r"\s*\(captured from [^)]*\)","",s,flags=re.I)
 parts=[p.strip()for p in re.split(r"\s*;\s*",s)if p.strip()]
 parts=[p for p in parts if not re.match(
 r"^(?:owner\s+matched\s+to\s+\S+|captured\s+from\s+.+)$",p,re.I)]
 if rf_lbl:parts=[rf_lbl]+[p for p in parts if p.lower()!=rf_lbl.lower()]
 for r in rc:
  if r.lower()not in{p.lower()for p in parts}:parts.append(r)
 return clean_txt("; ".join(parts))
def _parse_note_allocs(p,pid):
 m=ALLOCS_RE.search(p.get("notes")or "")
 if not m:return[]
 out=[]
 for ix,ch in enumerate(m.group(1).split("~"),1):
  ch=ch.strip()
  if "|" in ch:aid,rid,iid,jid,amt=(ch.split("|")+[""]*5)[:5]
  elif "=" in ch:rid,amt=ch.split("=",1);aid,iid,jid=f"PA-FB-{pid}-{ix}","",""
  else:continue
  out.append({"allocation_id":aid,"payment_id":pid,"invoice_id":iid,"job_id":jid,
  "amount":amt,"notes":"","invoice_row_id":rid})
 return out
def _inv_rid(inv,iidx,used):
 g=lambda k:(inv.get(k)or "").strip()
 r=_inv_rid_raw(inv)or(f"SRC:{g('money_app_ref')}" if g("money_app_ref")else "")
 if not r:
  c=":".join(("INV",g("job_id"),g("invoice_id"),(g("kind")or "invoice").lower(),
  g("sent_on"),g("total_inc_gst")))
  r=c if c not in used else f"{c}#{iidx+1}"
 if r in used:r=f"{r}#{iidx+1}"
 used.add(r);return r
def _credit_for(inv):
 raw=(inv.get("credit_for")or inv.get("linked_invoice_id")or "").strip()
 if raw:return raw
 for k in("reasons","notes","checks"):
  m=CREDFOR_RE.search(inv.get(k)or "")
  if m:return m.group(1)
 return ""
def _pay_rid(p):
 raw=(p.get("invoice_row_id")or "").strip()
 if raw:return raw
 m=ROW_ID_RE.search(p.get("notes")or "")
 return m.group(1)if m else ""
def _resolve_target(rid_s,iid_s,jid_s,inv_by_rid,inv_by_id,no_cred=False):
 if rid_s:
  hit=inv_by_rid.get(rid_s)or inv_by_rid.get(rid_s.upper())
  if hit and(not no_cred or not is_credit(hit[1])):return hit[0]
  if not iid_s:return None
 if iid_s:
  cands=[x for x in inv_by_id.get(iid_s,[])
  if(not no_cred or not is_credit(x[1]))and inv_state(x[1])!="cancelled"]
  if len(cands)==1:return cands[0][0]
  if jid_s:
   sub=[x for x in cands if(x[1].get("job_id")or "").upper()==jid_s.upper()]
   if len(sub)==1:return sub[0][0]
 return None
def _inv_display_id(cfor,inv_by_rid,inv_by_id,jid=""):
 if not cfor:return ""
 tix=_resolve_target(cfor,cfor,jid,inv_by_rid,inv_by_id,no_cred=True)
 if tix is not None:
  for hit in inv_by_rid.values():
   if hit[0]==tix:return _inv_tag(hit[1])
 return "" if re.match(r"^(?:IR-|SRC:|INV:)",cfor,re.I)else cfor
def _lg_inv_count(lg):
 if not isinstance(lg,dict):return 0
 s=lg.get("sources")
 if isinstance(s,dict)and isinstance(s.get("invoices"),dict):
  try:return int(s["invoices"].get("count",0)or 0)
  except(TypeError,ValueError):pass
 if lg.get("invoiceCount")is not None:
  try:return int(lg["invoiceCount"])
  except(TypeError,ValueError):pass
 return len(lg["invoices"])if isinstance(lg.get("invoices"),list)else 0
def _job_cost_info(jid,j,rrs,lc_ov=None,lsrc_ov=None,ac_ov=None,split_errs=None):
 rc_s=(j.get("costs_inc_gst")or "").strip()
 lc_s=(j.get("labour_cost_inc_gst")or "").strip()if lc_ov is None else lc_ov.strip()
 ac_s=(j.get("actual_cost_inc_gst")or "").strip()if ac_ov is None else ac_ov.strip()
 lsrc=(j.get("labour_cost_source")or "").strip()if lsrc_ov is None else lsrc_ov.strip()
 rln,r_sum=[],D(0)
 for r in rrs:
  ra=dec_strict(r.get("amount")or r.get("total_inc_gst"))
  if ra is None:continue
  rid,sup=r.get("receipt_id")or "R-?",r.get("supplier")or "Receipt"
  rdt=fd(pd(r.get("date")))
  nt=(r.get("note")or "").strip()
  det=" | ".join(x for x in(sup,rdt,nt)if x)
  aid=(r.get("allocation_id")or "").strip()
  lbl=f"Receipt {rid} (split)" if aid else f"Receipt {rid}"
  rln.append({"id":aid or rid,"label":lbl,"detail":det,"amount":ms(ra)})
  r_sum+=ra
 has_r=bool(rln)
 has_se=bool(split_errs)
 rc_d=r_sum if has_r else(None if has_se else dec_strict(rc_s))
 lc_d=dec_strict(lc_s)
 ac_d=None if(has_se and not has_r and not lc_s)else dec_strict(ac_s)
 out_rc=ms(r_sum)if has_r else("" if has_se else rc_s)
 c_miss=[nm for nm,val in(("receipts",out_rc),("labour",lc_s))if not val]
 if has_se:c_miss.append("receipt split not settled")
 c_part=has_se or(bool(c_miss)and bool(out_rc or lc_s or ac_s))
 sum_d=((rc_d or D(0))+(lc_d or D(0)))if(rc_d is not None or lc_d is not None)else None
 mm,tac,msgs=False,"",[]
 if has_r and rc_s and not has_se:
  trc=dec_strict(rc_s)
  if trc is not None and trc!=r_sum:
   msgs.append(f"Cost mismatch on {jid}: counted receipts total {fm(r_sum)}, "
   f"but the saved receipts total says {fm(trc)}")
 if ac_d is not None and sum_d is not None and ac_d!=sum_d and not has_se:
  mm,tac=True,ms(ac_d)
  msgs.append(f"Cost mismatch on {jid}: counted receipts plus labour add up to {fm(sum_d)}, "
  f"but the saved total cost says {fm(ac_d)} (not shown as complete)")
  out_ac=ms(sum_d)
 elif has_se:out_ac=ms(sum_d)if sum_d is not None else ""
 elif ac_s:out_ac=ac_s
 elif sum_d is not None and not c_part:out_ac=ms(sum_d)
 else:out_ac=ac_s
 aln=list(rln)
 if not has_r and rc_d is not None:
  aln.append({"label":"Counted receipts","detail":"Recorded on job","amount":ms(rc_d)})
 if lc_d is not None:
  aln.append({"label":"Labour"+(f" ({lsrc})" if lsrc else ""),
  "detail":lsrc or "Recorded on job","amount":ms(lc_d)})
 return out_rc,lc_s,out_ac,c_part,c_miss,mm,tac,rln,aln,msgs
_AF_RE=re.compile(r"receipt_allocations\s*[:=]\s*",re.I)
def _parse_alloc_fb(txt):
 s=str(txt or "")
 m=_AF_RE.search(s)
 if not m:return[]
 try:p,_=json.JSONDecoder().raw_decode(s,m.end())
 except ValueError:return[]
 return[x for x in p if isinstance(x,dict)]if isinstance(p,list)else[]
def _split_mm_msg(sup,rtot,atot):
 s=sup or "supplier"
 df=rtot-atot
 if df>0:
  return(f"The {s} docket is {fmd(rtot)}, but the split adds to {fmd(atot)}. "
  f"Which job gets the other {fmd(df)}?")
 if df<0:
  return(f"The {s} docket is {fmd(rtot)}, but the split adds to {fmd(atot)} "
  f"({fmd(-df)} over). Which job should be reduced by {fmd(-df)}?")
 return f"The {s} docket ({fmd(rtot)}) has an incomplete split and is excluded until fixed."
def _doc_tax_state(doc,gst_on,is_quote=False):
 kv=_p_kv(doc.get("notes")or doc.get("reasons")or "")
 t=(doc.get("tax_treatment")or kv.get("tax_treatment")or "").strip().lower()
 if t in("gst","inc_gst","tax_invoice","gst_included"):return "gst"
 if t in("no_gst","none","regular"):return "no_gst"
 if t in("gst_free","gst-free","gst free"):return "gst_free"
 if t in("mixed","unknown"):return t
 rg=(doc.get("gst_registered_at_issue")or kv.get("gst_registered_at_issue")or "").strip().lower()
 if rg=="yes":return "gst"
 if rg=="no":return "no_gst"
 g=doc.get("gst_amount")or doc.get("tax")or kv.get("gst_amount")or ""
 if g and dec_strict(g)is not None:return "gst" if dec_strict(g)!=0 else "no_gst"
 ex=doc.get("total_ex_gst")or kv.get("total_ex_gst")or ""
 tot=dec_strict(doc.get("total_inc_gst")or doc.get("total")or "")
 if ex and dec_strict(ex)is not None and tot is not None:
  return "gst" if tot>dec_strict(ex)else "no_gst"
 st=lc(doc,"status")
 is_dft=(st=="draft")if is_quote else(inv_state(doc)=="draft")
 if is_dft and not pd(doc.get("sent_on")):return "gst" if gst_on else "no_gst"
 return "unknown"
def _docs_tax_meta(docs,gst_on,tnm="GST",noun="invoice",is_quote=False):
 trs=[_doc_tax_state(d,gst_on,is_quote=is_quote)for d in docs]
 if not trs:
  return((f" inc {tnm}",f"inc {tnm}")if gst_on else("",""))+(False,"")
 s=set(trs)
 if s=={"gst"}:return f" inc {tnm}",f"inc {tnm}",(not gst_on),""
 if s=={"no_gst"}:return "","No GST charged",True,"No GST charged"
 if s=={"gst_free"}:return "","GST-free",True,"GST-free"
 if s=={"unknown"}:return "","tax unknown",True,"tax unknown"
 ps=[]
 for k,lbl in(("no_gst","No GST"),("gst_free","GST-free"),("mixed","mixed-tax"),
 ("unknown","tax-unknown")):
  c=trs.count(k)
  if c:ps.append((c,f"{c} {lbl}"))
 body=(" and ".join(x[1]for x in ps)if len(ps)<=2
 else ", ".join(x[1]for x in ps[:-1])+f" and {ps[-1][1]}")
 sfx_n=noun if(ps and ps[-1][0]==1)else f"{noun}s"
 note=(f"includes {body} {sfx_n}" if "gst" in s else f"{body} {sfx_n}")
 hdg="mixed tax, partial" if "unknown" in s else "mixed tax"
 return "",hdg,True,note
def _inv_ex(inv,tr,gst_on=True):
 tot=dec(inv.get("total_inc_gst"))or D(0)
 kv=_p_kv(inv.get("notes")or inv.get("reasons")or "")
 trt=(inv.get("tax_treatment")or kv.get("tax_treatment")or "").strip().lower()
 reg=(inv.get("gst_registered_at_issue")or kv.get("gst_registered_at_issue")or "").lower()
 exr=inv.get("total_ex_gst")or kv.get("total_ex_gst")or ""
 gstr=inv.get("gst_amount")or inv.get("tax")or kv.get("gst_amount")or ""
 if exr and dec(exr)is not None:return dec(exr),False,"ex GST"
 if gstr and dec(gstr)is not None:
  gv=dec(gstr)
  return(tot-gv).quantize(D("0.01")),False,("ex GST" if gv!=0 else "no GST")
 if trt in("gst","inc_gst","tax_invoice","gst_included")or reg=="yes":
  return(tot/(D(1)+tr/D(100))).quantize(D("0.01")),False,"ex GST"
 if trt in("no_gst","gst_free","none","regular")or reg=="no":
  return tot,False,("GST-free" if trt=="gst_free" else "no GST")
 return tot,False,"unknown"
def _rec_adj(tot,taxr,exr,grr,trr,gst_on):
 gr,tr=(grr or "").strip().lower(),(trr or "").strip().lower()
 if(not gst_on)or gr in("no","false","nonrecoverable","non-recoverable"):
  return tot,False,"GST included"
 if tr in("no_gst","gst_free","none"):return tot,False,"GST-free"
 if exr and dec(exr)is not None:return dec(exr),False,"ex GST"
 if taxr not in(None,"")and dec(taxr)is not None:
  tv=dec(taxr)
  return(tot-tv).quantize(D("0.01")),False,("ex GST" if tv>0 else "no GST")
 return tot,True,"receipt GST not recorded"
_PJ_RE=re.compile(r"(?:^|[;\n])\s*pending_job(?:s|_ids)\s*[:=]\s*([^;\n]+)",re.I)
def _parse_pend_jids(txt):
 out=[]
 for m in _PJ_RE.finditer(str(txt or "")):
  for p in re.split(r"[,;\n]+",m.group(1)):
   s=p.strip()
   if s and s not in out:out.append(s)
 return out
def _resolve_rec_allocs(recs,allocs,gst_on,chk):
 ab={}
 for al in allocs:
  rid=(al.get("receipt_id")or "").strip()
  if rid:ab.setdefault(rid,[]).append(al)
 by_j,seen,seen_r,out,unconf,serr,sdet={},set(),set(),[],{},{},{}
 for r in recs:
  rid,jid=(r.get("receipt_id")or "").strip(),(r.get("job_id")or "").strip()
  if not rid or rid in seen_r:continue
  seen_r.add(rid)
  st=(r.get("status")or "counted").strip().lower()
  if st=="archived":continue
  dt_s,sup=r.get("date",""),r.get("supplier")or "Receipt"
  rper=pd(dt_s).strftime("%Y-%m")if pd(dt_s)else ""
  rtot=dec_strict(r.get("total_inc_gst"))
  rsn=r.get("reasons")or r.get("notes")or ""
  als=ab.get(rid)or _parse_alloc_fb(rsn)
  pj_n=_parse_pend_jids(rsn)
  if st=="date to confirm" or "date to confirm" in rsn.lower():
   for tj in([jid]if jid else[(a.get("job_id")or "").strip()for a in als]):
    if tj:unconf.setdefault(tj,[]).append(rid)
   continue
  if st=="split pending":
   if als and rtot is not None and rtot>0:
    ptot=sum((dec_strict(a.get("amount")or a.get("amount_inc_gst"))or D(0))for a in als)
    msg=(_split_mm_msg(sup,rtot,ptot)if ptot!=rtot else(
    f"The {sup} docket ({fmd(rtot)}) still needs to be split across jobs "
    "before it counts in job costs."))
   else:
    msg=(f"The {sup} docket ({fmd(rtot or D(0))}) still needs to be split across jobs "
    "before it counts in job costs.")
   chk.append(msg)
   pjs=[x for x in([jid]+pj_n+[(a.get("job_id")or "").strip()for a in als])if x]
   for tj in dict.fromkeys(pjs):
    if msg not in serr.get(tj,[]):serr.setdefault(tj,[]).append(msg)
    sdet.setdefault(tj,[]).append((sup,rper))
   continue
  if st and st!="counted":continue
  if rtot is None or rtot<=0:continue
  if als:
   vals,ok,tot,seen_a=[],True,D(0),set()
   for ix,al in enumerate(als,1):
    aid=(al.get("allocation_id")or f"{rid}#{ix}").strip()
    if aid in seen_a:continue
    seen_a.add(aid)
    kd=(al.get("kind")or "job").strip().lower()
    am=dec_strict(al.get("amount")or al.get("amount_inc_gst"))
    aj=(al.get("job_id")or "").strip()
    if kd not in("job","overhead")or am is None or am<=0 or(kd=="job" and not aj):
     ok=False;break
    tot+=am;vals.append((aid,kd,aj,am,al))
   if(not ok)or tot!=rtot:
    msg=_split_mm_msg(sup,rtot,tot)
    chk.append(msg)
    ajs=[x for x in([(a.get("job_id")or "").strip()for a in als]+pj_n+[jid])if x]
    for aj in dict.fromkeys(ajs):
     if msg not in serr.get(aj,[]):serr.setdefault(aj,[]).append(msg)
     sdet.setdefault(aj,[]).append((sup,rper))
    continue
   rtax=dec_strict(r.get("tax")or r.get("gst_amount"))
   for aid,kd,aj,at,al in vals:
    if kd=="overhead" or not aj or aid in seen:continue
    seen.add(aid)
    ad=al.get("date")or dt_s
    nt=(al.get("note")or "").strip()
    by_j.setdefault(aj,[]).append({"allocation_id":aid,"receipt_id":rid,"job_id":aj,
    "supplier":sup,"date":ad,"amount":ms(at),"note":nt})
    atx=al.get("tax")or al.get("gst_amount")
    if not atx and rtax is not None and rtot>0:
     atx=ms((rtax*at/rtot).quantize(D("0.01")))
    cv,tp,tn=_rec_adj(at,atx,al.get("amount_ex_gst"),
    al.get("gst_recoverable")or r.get("gst_recoverable"),
    al.get("tax_treatment")or r.get("tax_treatment"),gst_on)
    out.append({"id":aid,"rid":rid,"jid":aj,"sup":sup,"dt":ad,
    "per":(pd(ad).strftime("%Y-%m")if pd(ad)else ""),"amt":cv,"inc":at,
    "tp":tp,"mm":False,"tn":tn})
  elif jid and rid not in seen:
   seen.add(rid)
   by_j.setdefault(jid,[]).append(r)
   cv,tp,tn=_rec_adj(rtot,r.get("tax")or r.get("gst_amount"),r.get("total_ex_gst"),
   r.get("gst_recoverable"),r.get("tax_treatment"),gst_on)
   out.append({"id":rid,"rid":rid,"jid":jid,"sup":sup,"dt":dt_s,
   "per":(pd(dt_s).strftime("%Y-%m")if pd(dt_s)else ""),"amt":cv,"inc":rtot,
   "tp":tp,"mm":False,"tn":tn})
 return by_j,out,unconf,serr,sdet
def _issued_rev_list(invs,tr,gst_on=True):
 seen,out=set(),[]
 for iv in invs:
  st=lc(iv,"status")
  if st in("draft","cancelled","void","superseded")or "review" in st or "draft" in st:
   continue
  if st not in("sent","paid","issued")and not pd(iv.get("sent_on")):continue
  iid=iv.get("invoice_id")or iv.get("invoice_number")or ""
  rkey=_inv_rid_raw(iv)or iid
  if not rkey or rkey in seen:continue
  seen.add(rkey)
  cr=is_credit(iv)
  sd=iv.get("sent_on")or ""
  tts=dec_strict(iv.get("total_inc_gst"))
  txt_z=" ".join(iv.get(k)or "" for k in("reasons","checks","notes"))
  bad=(not cr)and(tts is None or(tts==D(0)and not ZERO_OK_RE.search(txt_z)))
  rv,est,tn=(D(0),False,"unverified")if bad else _inv_ex(iv,tr,gst_on)
  out.append({"id":iid or rkey,"tag":_inv_tag(iv)or iid or rkey,"jid":iv.get("job_id",""),
  "cr":False if bad else cr,"dt":sd,"per":(pd(sd).strftime("%Y-%m")if pd(sd)else ""),
  "amt":D(0)if bad else(-abs(rv)if cr else abs(rv)),"unk":est,
  "tunk":(not bad and tn=="unknown"),"tn":tn,"bad":bad})
 return out
# Moved visits and after-hours visit tagging.
def _moves(acts):
 pv,out={},{}
 for a in acts:
  w=a.get("what")or ""
  if a.get("kind")=="visit_move_preview" and "{" in w:
   try:pv[a.get("activity_id")]=json.loads(w[w.index("{"):w.rindex("}")+1])
   except ValueError:pass
  m=re.search(r"\(([^,()]+), event_id=(?:[^()]|\([^()]*\))*?, preview_id=([^)\s]+)\)",w)
  if a.get("kind")!="visit_moved" or not m:continue
  o=_parse_dt_obj((pv.get(m.group(2))or{}).get("old_start")or "")
  wy=w.split("; why: ",1)[1].strip()if "; why: " in w else ""
  n=out.get(m.group(1),(0,))[0]+1
  out[m.group(1)]=(n,("from "+fds(o.date())+" "+fmt_hm(o.hour,o.minute)if o else "")
  +(f" ({n} moves)" if n>1 else "")+(": "+wy if wy else ""))
 return{k:v[1].strip()for k,v in out.items()if v[1].strip()}
def _work_hm(raw):
 t=r"(\d{1,2})(?::(\d\d))?\s*(am|pm)?"
 m=re.match(rf"\s*{t}\s*-\s*{t}",(raw or "").lower())
 if not m:return None
 h=lambda x,mi,ap:(int(x)%12+(12 if ap=="pm" else 0)if ap else int(x))*60+int(mi or 0)
 return h(*m.group(1,2,3)),h(*m.group(4,5,6))
def _build_visits_data(sdir,act,jmeta,chk,as_of=None,sm=None,pmap=None):
 # G03: clash = same crew member or van; no crew = needs a crew
 hvs=(sdir/"visits.csv").exists()
 raw=read_tab(sdir,"visits",chk)if hvs else[
 {"visit_id":m.group(1).strip(),"job_id":j.get("job_id",""),"purpose":m.group(2).strip(),
 "start":m.group(3).strip(),"end":m.group(4).strip(),"event_id":m.group(5).strip(),
 "status":m.group(6).strip(),
 **({"crew":m.group(7),"van":m.group(8)}if m.group(7)is not None else{})}
 for j in act for m in VISIT_NT_RE.finditer(j.get("notes")or "")]
 has_v,act_ids=hvs or bool(raw),{j.get("job_id","")for j in act}
 sm=sm or{}
 wd_i={k:i for i,k in enumerate("mon tue wed thu fri sat sun".split())}
 wdays=set()
 for p in re.split(r"[,;]+",(sm.get("work_days")or "Mon-Fri").strip()):
  t=p.strip().lower()
  if "-" in t:
   a,b=(x.strip()[:3]for x in t.split("-",1))
   if a in wd_i and b in wd_i:
    wdays|={(wd_i[a]+k)%7 for k in range((wd_i[b]-wd_i[a])%7+1)}
  elif t[:3]in wd_i:wdays.add(wd_i[t[:3]])
 wdays=wdays or{0,1,2,3,4}
 doff={d for tok in re.split(r"[,;\s]+",sm.get("days_off")or "")if(d:=pd(tok))}
 af_r,at_r=(sm.get("away_from")or "").strip(),(sm.get("away_to")or "").strip()
 af=_parse_dt_obj(af_r)or(dt.datetime(d.year,d.month,d.day)if(d:=pd(af_r))else None)
 at=None
 if af and at_r:
  at=(dt.datetime(d2.year,d2.month,d2.day)+dt.timedelta(days=1)
  if re.fullmatch(r"\d{4}-\d{2}-\d{2}",at_r)and(d2:=pd(at_r))else _parse_dt_obj(at_r))
  if at and at<=af:af,at=None,None
 ft=lambda x:fmt_hm(x.hour,x.minute)
 mvd,whm=_moves(read_tab(sdir,"activity",chk)),_work_hm(sm.get("work_hours")or "")
 pnm={x.strip().lower():"You"if lc(p,"role")=="owner"else(p.get("name")or k).strip()
 for k,p in(pmap or{}).items()for x in(k,p.get("name")or k)}
 hcr=any("crew"in vr for vr in raw)
 vjob,v_items,sched,vwarns,vc_by_job,vnc={},[],[],[],{},[]
 for vr in raw:
  vjid=vr.get("job_id","")
  if not vjid:continue
  st=(vr.get("status")or "scheduled").strip().lower()
  if st=="cancelled":continue
  vs_r,ve_r=vr.get("start")or vr.get("start_date")or "",vr.get("end")or vr.get("end_date")or ""
  vs_d,vs_tm=parse_dt_val(vs_r)
  ve_d,ve_tm=parse_dt_val(ve_r)
  s_obj,e_obj=_parse_dt_obj(vs_r),_parse_dt_obj(ve_r)
  pr=(vr.get("purpose")or "").strip()
  pl,ev=VPURP.get(pr.lower(),pr or "Visit"),(vr.get("event_id")or "").strip()
  cw=[pnm.get(x.lower(),x)for x in re.split(r"\s*(?:[,;&+/]|\band\b)\s*",vr.get("crew")or "")if x]
  vn=(vr.get("van")or "").strip();kd={x.lower():x for x in cw+(["van "+vn]if vn else[])}
  # A visit's note: after hours (G14: starts outside work hours, on a day off or a
  # non-work day) and moved (G15: from when, and why)
  nt="; ".join(x for x in("after hours" if s_obj and(s_obj.weekday()not in wdays
  or s_obj.date()in doff or(whm and not whm[0]<=s_obj.hour*60+s_obj.minute<whm[1]))else "",
  f"moved {mvd[vr['visit_id']]}" if vr.get("visit_id")in mvd else "")if x)
  vobj={"id":vr.get("visit_id",""),"purpose":pl,**({"crew":", ".join(cw)}if cw else{}),
  **({"van":vn}if vn else{}),
  **({"xn":nt}if nt else{}),
  "start":f"{fd(vs_d)} {vs_tm}".strip()if vs_d else vs_r,
  "end":f"{fd(ve_d)} {ve_tm}".strip()if ve_d else ve_r,
  **({"eventId":ev}if ev else{}),**({"status":st}if st else{})}
  vjob.setdefault(vjid,[]).append(vobj)
  v_items.append((vs_d,vjid,pr.lower(),vobj,s_obj,e_obj))
  if(st!="done" and s_obj and e_obj and s_obj<e_obj
  and(not as_of or e_obj.date()>=as_of)and(not act_ids or vjid in act_ids)):
   sched.append((s_obj,e_obj,vjid,vobj,kd))
   if hcr and not cw and st=="scheduled":
    vobj["crew"]="";cl,stt=jmeta(vjid)
    vnc.append({"date":s_obj.date().isoformat(),"summary":f"No crew booked on {fd(s_obj.date())}: "
    f"{pl} for {cl} ({stt}, {ft(s_obj)}-{ft(e_obj)})"})
   dts=[s_obj.date()+dt.timedelta(days=i)
   for i in range(max(1,min(60,(e_obj.date()-s_obj.date()).days+1)))]
   ps=(["on a day off"]if any(d in doff for d in dts)else
   (["on a non-work day"]if any(d.weekday()not in wdays for d in dts)else[]))
   if af and((not at and e_obj>af)or(at and s_obj<at and e_obj>af)):
    ps.append("during your time away")
   if ps:
    off_s=" and ".join(ps)
    vobj["offDay"]=off_s
    cl,stt=jmeta(vjid)
    ws=(f"Visit booked {off_s} ({fd(s_obj.date())}): {pl} for {cl} "
    f"({stt}, {ft(s_obj)}-{ft(e_obj)})")
    vwarns.append({"date":s_obj.date().isoformat(),"summary":ws})
    vc_by_job.setdefault(vjid,[]).append(ws)
 sched.sort(key=lambda x:(x[0],x[1],x[3].get("id","")))
 vclashes,dbg=[],{}
 for i in range(len(sched)):
  sa,ea,ja,va,ka=sched[i]
  for k in range(i+1,len(sched)):
   sb,eb,jb,vb,kb=sched[k]
   who=" and ".join(ka[x]for x in ka if x in kb)
   if sa<eb and sb<ea and(not as_of or min(ea,eb).date()>=as_of)and(who or not hcr):
    for x in[x for x in ka if x in kb]or[""]:dbg.setdefault(x,[]).append((i,k))
    (cla,sta),(clb,stb)=jmeta(ja),jmeta(jb)
    ta,tb=f"{ft(sa)}-{ft(ea)}",f"{ft(sb)}-{ft(eb)}"
    summ=(f"Visit clash on {fd(sa.date())}: {va['purpose']} for {cla} ({sta}, {ta})"
    f" overlaps {vb['purpose']} for {clb} ({stb}, {tb})"
    +(f": {who} booked on both" if who else ""))
    va["clash"]=vb["clash"]=True
    wo=f", {who}" if who else ""
    ca_s,cb_s=f"{vb['purpose']} for {clb} ({tb}{wo})",f"{va['purpose']} for {cla} ({ta}{wo})"
    for v,c in((va,ca_s),(vb,cb_s)):
     v["clashWith"]=f"{v['clashWith']}; {c}"if v.get("clashWith")else c
    vclashes.append({"date":sa.date().isoformat(),"summary":summ})
    vc_by_job.setdefault(ja,[]).append(summ)
    if jb!=ja:vc_by_job.setdefault(jb,[]).append(summ)
 return has_v,vjob,v_items,vclashes,vc_by_job,vwarns,vnc,_dbl_book(dbg,sched,jmeta,ft)
def _page_tpl():
 """Readable Board Page template: (types head, body). //@late blocks become publish code parts."""
 head="""import {
Page, Section, Text, Segmented, Select, Input, Rows, Status, Button, useGrokTheme,
useState, useEffect, useRef, type CSSProperties, type MouseEvent
} from "grok/canvas";
type QL = { line: string; item: string; qty: string; unit: string; rate: string;
total: string; assumed: string; isVariation?: boolean; varAgreed?: boolean;
varHeld?: boolean; varHoldNote?: string };
type Q = { id: string; version: string; status: string; total: string; sentOn: string;
validUntil: string; score: string; band: string; assumptions: string; taxLabel?: string;
chaseChoice?: string; isCurrent?: boolean; isAccepted?: boolean; linesMissing?: boolean;
lines: QL[] };
type I = { id: string; label?: string; kind: string; status: string; statusLabel: string;
rowId?: string; isDraft: boolean; needsReview?: boolean; isCredit?: boolean; creditFor?: string;
credited?: string; badTotal?: boolean; rawTotal?: string; badTotalDisplay?: string;
unverified?: boolean; unvLabel?: string; reason: string; total: string; paid: string;
owing: string; due: string; sentOn: string; sentHow: string; taxLabel?: string;
chase?: string; chaseLabel?: string; chaseAmount?: string; chaseUntil?: string;
chaseNote?: string };
type P = { id: string; invoiceId: string; amount: string; receivedOn: string;
howKnown: string; notes: string };
type W = { id: string; wait: string; who: string; expectedBy: string };
type V = { id: string; purpose: string; start: string; end: string; eventId?: string;
status?: string; clash?: boolean; clashWith?: string; offDay?: string; crew?: string;
van?: string; xn?: string };
type VW = { date: string; summary: string };
type TP = { id: string; label: string; role: string; hoursLabel: string };
type TD = { date: string; label: string; cells: string[] };
type HeldTime = { id: string; jobId: string; title: string; detail: string; say: string };
type TInfo = { totalLabel: string; sourceLabel: string; ownerHours: string;
unpricedCrewHours: string; profitPartial: boolean; beforeOwnTime: boolean;
lumpOverlap: boolean; people: TP[]; days: TD[]; notes: string[] };
type JProf = { revenue: string; receipts: string; labour: string; directCost: string;
profit: string; marginPct: number | null; partial: boolean; gstEstimated?: boolean;
partialReasons: string[]; beforeOwnTime: boolean; ownerHours: string; label: string;
heading: string; taxBasis: string; notes: string[]; incL?: string[][] };
type PLine = { id: string; ref: string; note: string; amount: string; breakdownId?: string;
refNum?: number };
type PnlPer = { period: string; periodLabel: string; source: string; sourceLabel: string;
appName: string; basis: string; taxBasis: string; gstEstimated?: boolean; asOf: string;
reportRef: string; status: string; unavailable: boolean; hasPrior: boolean;
unavailableMessage: string; notReadYet?: boolean; notReadMessage?: string; lastReadAt?: string;
income: string; directCosts: string; grossProfit: string; overheads: string; left: string;
isLoss: boolean; shortfall: string; incomeLines: PLine[]; directCostLines: PLine[];
overheadLines: PLine[]; bIds: Record<string, string>; refs: Record<string, number>;
footerNote: string };
type JMJob = { jobId: string; client: string; title: string; revenue: string;
revUnverified?: boolean; directCost: string; profit: string; marginPct: number | null;
partial: boolean; beforeOwnTime: boolean; label: string; breakdownId: string; ref: number;
isCallout?: boolean };
type JMonth = { heading: string; period: string; periodLabel: string; source: string;
basis: string; taxBasis: string; gstEstimated?: boolean; asOf: string; revenue: string;
receipts: string; labour: string; profit: string; partial: boolean; beforeOwnTime: boolean;
breakdownId: string; ref: number; jobs: JMJob[]; note?: string;
held?: { total: string; breakdownId: string } };
type BRow = { id?: string; label: string; detail?: string; amount?: string;
hours?: string; days?: number; kind?: string; co?: boolean };
type Breakdown = { id: string; ref?: number; kind: string; title: string; figure: string;
expected?: string; window: string; rows: BRow[]; extra: BRow[]; totalLabel: string;
moneyTotal: string; note: string };
type Src = { app: string; text: string; ok: boolean };
type ReopenedArch = { jobId: string; client: string; title: string; shortTitle: string;
retainedJobId: string; owing: string; reason: string; offer: string; boardArchived: boolean;
invoices: string[]; breakdownId: string; ref: number; isCallout?: boolean };
type Job = { id: string; title: string; shortTitle: string; client: string;
clientPhone: string; clientEmail: string; clientContact: string; siteAddress: string;
homeApp: string; homeAppRef: string; homeAppText: string; homeAppUrl: string;
homeAppLinkLabel: string; cardType: string;
jobType: string; lane: string; isCallout?: boolean; column: string; sheetColumn: string;
start: string;
finish: string; finishedOn: string; claimSchedule: string; stillToBill: string;
progressClaimPaid: boolean; depositPaid: boolean; unbilledChip: string;
costPartial: boolean; costMissing: string[]; costMismatch?: boolean; typedActualCost?: string;
lastGoodOwing?: string; lastGoodDate?: string; progress: string; progressShort: string;
progressN: number; progressM: number; pct: number; done: boolean; paid: boolean;
moneyChip: string; hasDraftInvoice: boolean; crDrafts?: string[];
faceFlags: string[]; chaseBadges?: string[]; paidMark: string;
progressNote: string; overdueDays: number; dateTag: string; whyHere: string; stageNote?: string;
afterHours?: string;
needsEye: string[]; eyeExtra?: string[]; progressNoteExtra?: string; nextStep: string;
nextDue: string; nextDueShort: string; waits: string[]; waitRows: W[]; blocked: boolean;
stuck: boolean; stageEnteredOn?: string; daysInStage?: number | null; stuckAfterDays?: number;
stuckRule?: string; stageStuck?: boolean; stuckReasons?: string[]; thisWeek: boolean;
notes: string; crewNote?: string; notNeeded: string; openChecks: string;
quoted: string; estCost: string; receiptsCost: string; labourCost: string;
labourSource: string; labourSourceLabel?: string; actualCost: string; created: string;
updated: string; status: string; jobFilesUrl: string;
money: { invoiced: string; paid: string; credited?: string; owing: string };
moneyTaxSuffix?: string; moneyHeadingTax?: string;
bIds: Record<string, string>; refs?: Record<string, number>; quotes: Q[]; invoices: I[];
payments: P[]; visits?: V[]; hoursTotal?: string; time?: TInfo; heldTime?: HeldTime[];
profit?: JProf; arc?: boolean };
type LJ = { id: string; client: string; title: string; shortTitle: string; lane: string;
isCallout?: boolean; column: string; cardType: string; lostOn: string; reason: string;
moneyLine: string;
quotes: { id: string; version: string; status: string; total: string; sentOn: string }[];
invoices: { id: string; kind: string; status: string; total: string; paid: string;
owing: string; isCredit: boolean; creditFor: string; sentOn: string }[];
payments: { id: string; invoiceId: string; amount: string; receivedOn: string }[];
visits?: V[]; money: { net: string } };
// A month rolled up by the size guard: per Page group id, [bucket, last day, jobs, lines],
// each line [label, count, total]. DATA.rg: per group id, [one, many, unit, date words].
type Roll = { m: string; n: number; g: Record<string, [string, string, number, [string, number,
string][]][]> };
type Headline = { key: string; label: string; value: string; detail: string;
breakdownId: string; ref: number; detailBreakdownId?: string; detailRef?: number;
more?: { text: string; breakdownId: string } };
type ColInfo = { key: string; name: string; stageKey: string; lane: string; count: number;
breakdownId: string; ref: number };
type Data = { version: string; viewMode: string; ownerOnly: boolean; business: string;
asOf: string; asOfLabel: string; refreshedAt: string; weekWindow: string; taxSuffix: string;
exSuffix: string; sources: Src[]; hasVisitsSchema?: boolean;
visitClashes?: VW[]; doubleBookings?: VW[]; dbLine?: string; visitWarnings?: VW[];
visitNoCrew?: VW[];
moneyStatus: { verified: boolean; reason: string; bannerTitle?: string; bannerDetail?: string;
bannerAction?: string; lastGoodSummary: string; holdReminders: boolean };
headlines: Headline[]; tiles: { key: string; label: string; value: number | string;
breakdownId: string; ref: number }[];
week: { date: string; label: string; text: string; overdue: boolean; jobId?: string }[];
weekBreakdownId: string; weekRef: number; needsYouTime?: HeldTime[];
heldTimeBreakdownId?: string; heldTimeRef?: number;
reopenedArchived?: ReopenedArch[]; reopenedArchivedBreakdownId?: string;
reopenedArchivedRef?: number;
jobsMonth?: JMonth; jobsMonthByPeriod?: Record<string, JMonth>;
moneySnapshot?: { selectedPeriod: string; periods: PnlPer[] };
columns: ColInfo[]; lanes: string[]; jobs: Job[]; checks: string[];
arc?: (unknown[] | Roll)[]; lostJobs?: LJ[]; rg?: Record<string, string[]>;
groups?: { page: string; id: string; heading: string; rows: (TR & { jobId?: string;
bdId?: string })[] }[]; jobProfitNote?: string; reminders?: { ti?: string; cal: TR[] };
breakdowns: Record<string, Breakdown>; breakdownOrder?: string[] };
"""
 body="""
type View = "All jobs" | "Needs your eye" | "This week" | "Stuck";
const toN = (s: string) => { const n = Number(String(s || 0).replace(/[$, ]/g, ""));
return isFinite(n) ? n : 0; };
const fmtM = (s: string) => { if (s && s.indexOf("Unverified") === 0) return s;
const n = toN(s); return (n < 0 ? "-$" : "$") +
Math.abs(n).toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 }); };
const fmtDisp = (s: string) => { if (s && s.indexOf("Unverified") === 0) return s;
const n = toN(s); const a = Math.abs(n);
const w = Math.abs(a - Math.round(a)) < 1e-9; return (n < 0 ? "-$" : "$") +
a.toLocaleString("en-US", { minimumFractionDigits: w ? 0 : 2, maximumFractionDigits: 2 }); };
const fmtH = (s: string) => (Math.round(Number(s || 0) * 100) / 100).toString() + " h";
const lnTxt = (x: QL, ex: string) => {
const q = (x.qty + " " + x.unit).trim(), r = x.rate ? " @ " + fmtM(x.rate) : "";
const t = x.total ? " = " + fmtM(x.total) + ex : "";
const v = x.isVariation ? (x.varAgreed ? " [Variation - agreed]"
+ (x.varHoldNote ? " (" + x.varHoldNote + ")" : "") : " [Variation - unagreed]") : "";
return x.item + (q || r || t ? ": " + q + r + t : "") + v; };
const invTxt=(x:I)=>{
const s=x.statusLabel+(x.reason?" ("+x.reason+")":""),idL=x.id+(x.label?" - "+x.label:"");
if(x.isCredit)return idL+" (credit"+(x.creditFor?" on "+x.creditFor:"")+", "+s
+"): -"+fmtM(x.total);
const p=idL+" ("+x.kind+", "+s+"): ";
if(x.isDraft)return p+fmtM(x.total)+" (not sent)";
if(x.badTotal){const rcv=x.paid&&toN(x.paid)>0?"received "+fmtM(x.paid)+", ":"";
return p+(x.badTotalDisplay||"total missing")+" ("+rcv+"amount unverified)";}
if(x.needsReview)return p+fmtM(x.total)+" (confirm status)";
if(x.status==="cancelled")return idL+" ("+x.kind+", cancelled): "+fmtM(x.total);
if(x.unverified)return p+fmtM(x.total)+" ("+(x.unvLabel||"unverified")+")";
const tx=x.taxLabel?", "+x.taxLabel:"";
return idL+" ("+x.kind+", "+s+tx+"): "+fmtM(x.total)+" (received "+fmtM(x.paid)
+(x.credited?", credit "+fmtM(x.credited):"")
+", sent owing "+fmtM(x.owing)+(x.due?", due "+x.due:"")+")";};
const qHdr = (x: Q) => {
const tg: string[] = [], stl = (x.status || "").toLowerCase();
if (x.status && !(stl === "sent" && x.sentOn)) tg.push(x.status);
if (x.isCurrent && tg.indexOf("current") < 0) tg.push("current");
if (x.isAccepted && tg.indexOf("accepted") < 0) tg.push("accepted");
if (x.total) tg.push(fmtM(x.total));
if (x.taxLabel) tg.push(x.taxLabel);
if (x.sentOn) tg.push("sent " + x.sentOn);
if (x.validUntil) tg.push("valid " + x.validUntil);
if (x.chaseChoice) tg.push(x.chaseChoice);
return "Quote " + x.id + (x.version ? " v" + x.version : "") + " (" + tg.join(", ") + ")"; };
const invMeta = (x: I) => {
const ps: string[] = [], sl = (x.statusLabel || "").trim(), stl = sl.toLowerCase();
const how = x.sentHow ? " (" + x.sentHow + ")" : "";
if (stl === "sent") ps.push(x.sentOn ? "Sent " + x.sentOn + how : "Sent" + how);
else { if (sl) ps.push(sl.charAt(0).toUpperCase() + sl.slice(1));
if (x.sentOn && !x.isDraft) ps.push("sent " + x.sentOn + how); }
if (x.taxLabel) ps.push(x.taxLabel);
if (x.chaseLabel) ps.push(x.chaseLabel + (x.chaseAmount ? " " + fmtDisp(x.chaseAmount) : "")
+ (x.chaseUntil ? " until " + x.chaseUntil : "") + (x.chaseNote ? " - " + x.chaseNote : ""));
if (x.reason) ps.push(x.reason);
if (!x.isDraft && x.due) ps.push("due " + x.due);
return ps.join(" \u00b7 "); };
const waitLine = (w: W) => "- " + w.wait
+ (w.who && w.who.toLowerCase() !== "owner" ? " (" + w.who + ")" : "")
+ (w.expectedBy ? " by " + w.expectedBy : "");
const FOCUS_SEL = 'a[href],button:not([disabled]),input:not([disabled]),'
+ 'select:not([disabled]),textarea:not([disabled]),[tabindex]:not([tabindex="-1"])';
const FX: CSSProperties = { display:"flex", justifyContent:"space-between", alignItems:"center" };
const FXI: CSSProperties = { display:"inline-flex", alignItems:"center", gap:5, flexWrap:"wrap" };
const NO_BTN: CSSProperties = { background:"transparent", border:0, padding:0, cursor:"pointer" };
const CO_S: { dk: boolean; m: Record<string, boolean> } = { dk: false, m: {} };
const isDk = (c?: string) => { const s = (c || "").trim(); let r = 255, g = 255, b = 255;
const h = /^#([0-9a-f]{3}|[0-9a-f]{6})$/i.exec(s);
if (h) { const v = h[1].length === 3 ? h[1].replace(/(.)/g, "$1$1") : h[1];
r = parseInt(v.slice(0, 2), 16); g = parseInt(v.slice(2, 4), 16);
b = parseInt(v.slice(4, 6), 16); }
else { const m = /^rgba?\\((\\d+)\\s*,\\s*(\\d+)\\s*,\\s*(\\d+)/i.exec(s);
if (m) { r = +m[1]; g = +m[2]; b = +m[3]; } }
return r * 299 + g * 587 + b * 114 < 128000; };
const isCo = (j?: { lane?: string; cardType?: string; isCallout?: boolean }) => !!j
&& (!!j.isCallout || (!!j.lane && j.lane.toLowerCase() !== "main")
|| /^call[- ]?out$/i.test(j.cardType || ""));
function CoTag(p: { on?: boolean; sm?: boolean }) {
if (!p.on) return null;
return (<b data-callout-tag="1" style={{display:"inline-flex", alignItems:"center",
padding:p.sm ? "0 4px" : "1px 6px", borderRadius:999, fontSize:p.sm ? 10 : 11, fontWeight:700,
lineHeight:"1.2", whiteSpace:"nowrap", flexShrink:0,
background:CO_S.dk ? "#7c3aed" : "#6d28d9", color:"#ffffff"}}>Call out</b>); }

function HeldBox(p: { rows: HeldTime[]; mut: string; brd: string; acc: string; top?: boolean }) {
return (<>{p.rows.map((ht, hi) => (
<div key={ht.id || String(hi)} data-needs-you-row={ht.id || String(hi)}
style={{padding:"9px 12px", borderTop:(hi || p.top) ? "1px solid " + p.brd : 0}}>
<div style={{...FXI, fontWeight:600, fontSize:14}}><span>{ht.title}</span>
<CoTag on={!!(ht.jobId && CO_S.m[ht.jobId])} /></div>
<div style={{fontSize:13, color:p.mut, marginTop:2}}>{ht.detail}</div>
<div style={{fontSize:13, color:p.acc, marginTop:3}}>{ht.say}</div>
</div>))}</>); }

function BreakdownBox(p: { b: Breakdown; close: () => void; compact?: boolean;
box: CSSProperties; mut: string; brd: string; acc: string }) {
const { b, close, compact, box, mut, brd, acc } = p;
const fs = compact ? 11 : 12;
const stop = (ev: MouseEvent<HTMLDivElement>) => ev.stopPropagation();
return (<div style={box} onClick={stop} data-breakdown-id={b.id}>
<div style={{...FX, gap:6}}>
<div style={{fontWeight:600, color:acc}}>{b.title + ": " + b.figure}</div>
<Button label="Close" onClick={close} variant="quiet" /></div>
{b.window ? <div style={{color:mut, fontSize:fs, marginTop:2}}>{b.window}</div> : null}
<div style={{marginTop:6}}>
{b.rows.length === 0 ? <div style={{color:mut, fontSize:fs}}>None in this breakdown.</div>
: b.rows.map((r, i) => (<div key={String(i) + "-" + (r.id || r.label)} style={{display:"flex",
justifyContent:"space-between", gap:8, padding:"3px 0",
borderTop:i ? "1px solid " + brd : undefined, fontSize:fs}}>
<div style={{minWidth:0, flex:1}}><div style={FXI}><span>{r.label}</span>
<CoTag on={r.co || !!(r.id && CO_S.m[r.id])} /></div>
{r.detail ? <div style={{color:mut}}>{r.detail}</div> : null}</div>
{b.kind === "hours" && r.hours ? <div style={{fontWeight:600, whiteSpace:"nowrap"}}>
{fmtH(r.hours)}</div> : (r.amount ? <div style={{fontWeight:600, whiteSpace:"nowrap"}}>
{fmtM(r.amount)}</div> : null)}</div>))}</div>
{b.extra.length > 0 ? <div style={{marginTop:6, paddingTop:4, borderTop:"1px dashed " + brd,
fontSize:fs, color:mut}}>{b.extra.map((x, i) => <div key={String(i) + "-" + x.label}>
{x.label + (x.detail ? " - " + x.detail : "")}</div>)}</div> : null}
{b.note ? <div style={{marginTop:4, fontSize:11, color:mut}}>{b.note}</div> : null}
<div style={{marginTop:6, paddingTop:4, borderTop:"1px solid " + brd, fontWeight:600,
fontSize:fs}}>{b.totalLabel}</div></div>); }

//@late
K.MoneySnapBox =
function MoneySnapBox(p: { ms?: { selectedPeriod: string; periods: PnlPer[] }; jm?: JMonth;
jmMap?: Record<string, JMonth>; per: string; setPer: (v: string) => void; selB: string;
togB: (id: string) => void; elev: string; sub: string; pri: string; mut: string; brd: string;
acc: string; accSub: string; ff: string; radLg: number; box: CSSProperties }) {
const { ms, jm, jmMap, per, setPer, selB, togB, elev, sub, pri, mut, brd, acc, accSub,
ff, radLg, box } = p;
const ap = ms ? (ms.periods.find((x) => x.period === per) || ms.periods[0]) : undefined;
const ajm = (jmMap && jmMap[per]) || jm;
const card: CSSProperties = { background:elev, border:"1px solid " + brd, borderRadius:radLg,
marginTop:8, overflow:"hidden", fontFamily:ff, color:pri };
const figB = (act: boolean, col?: string): CSSProperties => ({
background:act ? accSub : "transparent", border:0, borderBottom:"2px dotted " + (col || acc),
borderRadius:4, padding:"4px 6px", minHeight:36, cursor:"pointer", fontFamily:ff, fontSize:16,
fontWeight:700, color:col || acc, fontVariantNumeric:"tabular-nums", whiteSpace:"nowrap" });
const subFigB = (act: boolean): CSSProperties => ({ ...figB(act, mut), fontSize:13,
fontWeight:600, minHeight:28, padding:"2px 4px" });
const tbl: CSSProperties = { width:"100%", borderCollapse:"collapse", fontSize:14 };
const th: CSSProperties = { padding:"9px 12px", textAlign:"left", fontWeight:500,
borderTop:"1px solid " + brd, verticalAlign:"baseline" };
const td: CSSProperties = { padding:"9px 12px", textAlign:"right", whiteSpace:"nowrap",
borderTop:"1px solid " + brd, fontVariantNumeric:"tabular-nums", verticalAlign:"baseline" };
const ohBids = ap ? ap.overheadLines.map((x) => x.breakdownId || "").filter(Boolean) : [];
const pBids = ap ? [...Object.values(ap.bIds), ...ohBids] : [];
const hld = ajm ? ajm.held : undefined;
const jBids = ajm ? [ajm.breakdownId, ...ajm.jobs.map((x) => x.breakdownId),
...(hld ? [hld.breakdownId] : [])] : [];
const abP = selB && pBids.indexOf(selB) >= 0 ? DATA.breakdowns[selB] : undefined;
const abJ = selB && jBids.indexOf(selB) >= 0 ? DATA.breakdowns[selB] : undefined;
const gpN = ap ? Math.max(0, Number(ap.grossProfit || 0)) : 0;
const ohN = ap ? Math.max(0, Number(ap.overheads || 0)) : 0;
const ohPct = gpN > 0 ? Math.min(100, Math.round((ohN / gpN) * 100)) : 0;
const lfPct = gpN > 0 ? Math.max(0, 100 - ohPct) : 0;
const showNums = !!(ap && !ap.notReadYet && (!ap.unavailable || ap.hasPrior));
return (<div data-money-snapshot="1">
{ap ? (<Section heading={"Money snapshot (" + ap.periodLabel + ", " + ap.taxBasis + ")"}>
{ms && ms.periods.length > 1 ? (<div style={{display:"flex", flexWrap:"wrap", gap:6,
marginTop:4}}>{ms.periods.map((x) => (<button key={x.period} type="button"
data-pnl-period={x.period} onClick={() => setPer(x.period)} style={{padding:"6px 10px",
minHeight:36, borderRadius:8, border:"1px solid " + (x.period === ap.period ? acc : brd),
background:x.period === ap.period ? accSub : sub, color:pri, fontFamily:ff, fontSize:13,
fontWeight:600, cursor:"pointer"}}>{x.periodLabel}</button>))}</div>) : null}
<div style={card}>
{ap.notReadYet ? (<div data-pnl-not-read="1" style={{padding:"10px 12px",
background:sub, borderBottom:"1px solid " + brd, fontSize:14, fontWeight:600}}>
{ap.notReadMessage}</div>) : null}
{ap.unavailable ? (<div data-pnl-unavailable="1" style={{padding:"10px 12px",
background:sub, borderBottom:"1px solid " + brd, fontSize:14, fontWeight:600}}>
{ap.unavailableMessage}</div>) : null}
{showNums ? (<div>
<div style={{padding:"10px 12px", borderBottom:"1px solid " + brd, fontSize:13, color:mut,
display:"flex", flexWrap:"wrap", gap:"4px 10px", alignItems:"center"}}>
<span>{ap.sourceLabel + " \u00b7 " + ap.basis + " basis" + (ap.reportRef ? " \u00b7 "
+ ap.reportRef : "") + " \u00b7 As of " + ap.asOf}</span>
{ap.status !== "verified" ? <Status tone="warning">{ap.status === "partial" ? "Partial"
: "Unverified"}</Status> : null}</div>
<div data-business-bar="1" style={{padding:"12px", borderBottom:"1px solid " + brd}}>
<div style={{display:"flex", flexWrap:"wrap", gap:"10px 18px", alignItems:"baseline"}}>
<div><div style={{fontSize:12, color:mut}}>Business gross profit</div>
<button type="button" data-pnl-fig="gp" style={figB(selB === ap.bIds.grossProfit)}
onClick={() => togB(ap.bIds.grossProfit)}>{fmtDisp(ap.grossProfit)}</button></div>
<div><div style={{fontSize:12, color:mut}}>Overheads</div>
<button type="button" data-pnl-fig="oh" style={figB(selB === ap.bIds.overheads)}
onClick={() => togB(ap.bIds.overheads)}>{fmtDisp(ap.overheads)}</button></div>
<div><div style={{fontSize:12, color:mut}}>Left</div>
<button type="button" data-pnl-fig="left"
style={figB(selB === ap.bIds.left, ap.isLoss ? "#a11d0c" : undefined)}
onClick={() => togB(ap.bIds.left)}>{fmtDisp(ap.left)}</button></div>
{ap.isLoss && ap.bIds.shortfall ? (<div><div style={{fontSize:12, color:"#a11d0c"}}>Shortfall
</div><button type="button" data-pnl-fig="sf" style={figB(selB === ap.bIds.shortfall, "#a11d0c")}
onClick={() => togB(ap.bIds.shortfall)}>{fmtDisp(ap.shortfall) + " shortfall"}</button></div>)
: null}</div>
{!ap.isLoss && gpN > 0 ? (<div role="img"
aria-label={"Overheads " + fmtDisp(ap.overheads) + " and Left " + fmtDisp(ap.left)
+ " of Business gross profit " + fmtDisp(ap.grossProfit)}
style={{display:"flex", gap:2, height:10, marginTop:10, borderRadius:5, overflow:"hidden",
background:sub}}>
<div style={{width:String(ohPct) + "%", background:"#7d8790"}} />
<div style={{width:String(lfPct) + "%", background:"#0d5c34"}} /></div>) : (ap.isLoss ? (
<div role="img" aria-label={"Loss: Left " + fmtDisp(ap.left) + ", shortfall "
+ fmtDisp(ap.shortfall)} style={{height:10, marginTop:10, borderRadius:5,
background:"#dc3c3d"}} />) : null)}</div>
<table style={tbl}><tbody>
<tr><th style={{...th, borderTop:0}}>Income</th><td style={{...td, borderTop:0}}>
<button type="button" data-pnl-fig="inc" style={figB(selB === ap.bIds.income)}
onClick={() => togB(ap.bIds.income)}>{fmtDisp(ap.income)}</button></td></tr>
<tr><th style={th}>Direct costs</th><td style={td}>
<button type="button" data-pnl-fig="dc" style={figB(selB === ap.bIds.directCosts)}
onClick={() => togB(ap.bIds.directCosts)}>{fmtDisp(ap.directCosts)}</button></td></tr>
<tr><th style={{...th, fontWeight:700}}>Business gross profit</th><td style={td}>
<button type="button" style={figB(selB === ap.bIds.grossProfit)}
onClick={() => togB(ap.bIds.grossProfit)}>{fmtDisp(ap.grossProfit)}</button></td></tr>
<tr><th style={th}>Overheads</th>
<td style={td}><button type="button" style={figB(selB === ap.bIds.overheads)}
onClick={() => togB(ap.bIds.overheads)}>{fmtDisp(ap.overheads)}</button></td></tr>
{ap.overheadLines.map((x, oi) => (<tr key={x.id || String(oi)} data-oh-row="1">
<th style={{...th, borderTop:0, paddingTop:2,
paddingBottom:oi === ap.overheadLines.length - 1 ? 8 : 2, paddingLeft:24, fontSize:13,
color:mut, fontWeight:400}}>{x.ref}</th>
<td style={{...td, borderTop:0, paddingTop:2,
paddingBottom:oi === ap.overheadLines.length - 1 ? 8 : 2}}>
{x.breakdownId ? (<button type="button" style={subFigB(selB === x.breakdownId)}
onClick={() => togB(x.breakdownId || "")}>{fmtDisp(x.amount)}</button>)
: <span style={{fontSize:13, color:mut}}>{fmtDisp(x.amount)}</span>}</td></tr>))}
<tr><th style={{...th, fontWeight:700, borderTop:"1.5px solid " + pri}}>Left</th>
<td style={{...td, borderTop:"1.5px solid " + pri}}>
<button type="button" style={figB(selB === ap.bIds.left, ap.isLoss ? "#a11d0c" : undefined)}
onClick={() => togB(ap.bIds.left)}>{fmtDisp(ap.left)}</button></td></tr>
</tbody></table></div>) : null}
<div style={{padding:"8px 12px", borderTop:"1px solid " + brd, fontSize:13, color:mut}}>
{ap.footerNote}</div></div>
{abP ? <BreakdownBox b={abP} close={() => togB("")} box={box} mut={mut} brd={brd}
acc={acc} /> : null}</Section>) : null}
{ajm ? (<Section heading={ajm.heading + " (" + ajm.periodLabel + ", " + ajm.taxBasis
+ (ajm.partial && !ajm.taxBasis.endsWith("partial") ? ", partial" : "") + ")"}>
<div data-jobs-month="1" style={card}>
<div style={{padding:"10px 12px", borderBottom:"1px solid " + brd, fontSize:13, color:mut,
...FX, flexWrap:"wrap", gap:6}}>
<span style={{display:"inline-flex", flexWrap:"wrap", gap:"4px 8px", alignItems:"center"}}>
<span>{ajm.source + " \u00b7 " + ajm.basis + " \u00b7 As of " + ajm.asOf}</span>
{ajm.partial ? <Status tone="warning">Partial</Status> : null}</span>
<button type="button" data-jm-fig="total" style={figB(selB === ajm.breakdownId)}
onClick={() => togB(ajm.breakdownId)}>{fmtDisp(ajm.profit)}</button></div>
{ajm.note ? <div style={{padding:"8px 12px", borderBottom:"1px solid " + brd, fontSize:13,
color:mut}}>{ajm.note}{hld ? <button type="button" data-jm-held="1" style={subFigB(selB
=== hld.breakdownId)} onClick={() => togB(hld.breakdownId)}>{fmtDisp(hld.total)}</button> : null}
</div> : null}
{ajm.jobs.length === 0 ? <div style={{padding:"10px 12px", fontSize:13, color:mut}}>
No dated job income or costs in this month.</div> : (
<table style={tbl}><tbody>{ajm.jobs.map((jr, i) => (<tr key={jr.jobId}>
<th style={{...th, borderTop:i ? "1px solid " + brd : 0}}>
<div style={{...FXI, fontWeight:600}}><span>{jr.client + " \u00b7 " + jr.title}</span>
<CoTag on={jr.isCallout || !!CO_S.m[jr.jobId]} /></div>
<div style={{fontSize:12, color:mut}}>{"Invoiced "
+ (jr.revUnverified ? "unverified" : fmtDisp(jr.revenue)) + ", costs "
+ fmtDisp(jr.directCost) + (jr.partial ? " \u00b7 " + jr.label.split(" (")[0] : "")
+ (jr.beforeOwnTime ? " \u00b7 before your own time" : "")}</div></th>
<td style={{...td, borderTop:i ? "1px solid " + brd : 0}}>
<button type="button" data-jm-job={jr.jobId} style={figB(selB === jr.breakdownId)}
onClick={() => togB(jr.breakdownId)}>{fmtDisp(jr.profit)}</button>
{jr.marginPct !== null ? <span style={{marginLeft:6, fontSize:12, color:mut}}>
{String(jr.marginPct) + "%"}</span> : null}</td></tr>))}</tbody></table>)}</div>
{abJ ? <BreakdownBox b={abJ} close={() => togB("")} box={box} mut={mut} brd={brd}
acc={acc} /> : null}</Section>) : null}</div>); };
K.Card =
function Card(p: { j: Job; on: boolean; tap: () => void; cbId: string; openB: (id: string) => void;
openFull: (id: string, el: HTMLButtonElement) => void; blk: CSSProperties; box: CSSProperties;
ln1: CSSProperties; trk: string; fil: string; mut: string; brd: string; acc: string;
numBtn: (act: boolean) => CSSProperties; detBtn: (act: boolean) => CSSProperties; bdBox:
CSSProperties }) {
const { j, on, tap, cbId, openB, openFull, blk, box, ln1, trk, fil, mut, brd, acc,
numBtn, detBtn, bdBox } = p;
const hitB = (id: string) => (ev: MouseEvent<HTMLButtonElement>) => {
ev.stopPropagation(); openB(cbId === id ? "" : id); };
const hitDet = (ev: MouseEvent<HTMLButtonElement>) => { ev.stopPropagation(); tap(); };
const hitFull = (ev: MouseEvent<HTMLButtonElement>) => {
ev.stopPropagation(); openFull(j.id, ev.currentTarget); };
const stopA = (ev: MouseEvent<HTMLAnchorElement>) => ev.stopPropagation();
const detId = "job-details-" + j.id;
const detLbl = (on ? "Hide details for " : "Show details for ") + j.id + " " + j.client;
const lnk: CSSProperties = { color:acc, textDecoration:"underline" };
const haBtn: CSSProperties = { display:"flex", alignItems:"center", minHeight:44, padding:"0 8px",
borderRadius:6, border:"1px solid " + acc, color:acc, textDecoration:"none", fontWeight:600,
fontSize:12, boxSizing:"border-box" };
const cb = cbId ? DATA.breakdowns[cbId] : undefined;
const hasFlags = j.overdueDays > 0 || j.blocked || (j.stuck && !j.blocked && !j.overdueDays)
|| j.needsEye.length > 0 || j.hasDraftInvoice || !!(j.crDrafts && j.crDrafts.length)
|| !!j.unbilledChip || !!(j.chaseBadges && j.chaseBadges.length > 0) || !!j.stageNote
|| j.afterHours;
const ct = (j.clientContact && j.clientContact.toLowerCase() !== j.client.toLowerCase())
? j.client + " | " + j.clientContact : j.client;
const ds = [j.start ? "Start " + j.start : "", j.finish ? "Planned finish " + j.finish : "",
j.finishedOn ? "Finished " + j.finishedOn : ""].filter(Boolean).join(" | ");
const mLink = (label: string, bid: string) => (
<button type="button" style={numBtn(cbId === bid)} onClick={hitB(bid)}>{label}</button>);
const telHref = j.clientPhone ? "tel:" + j.clientPhone.replace(/[^+0-9]/g, "") : "";
const mapHref = j.siteAddress ? "https://maps.google.com/?q=" +
encodeURIComponent(j.siteAddress) : "";
return (<div style={box} onClick={tap}>
<div style={{...FX, gap:4, flexWrap:"wrap"}}><span style={{display:"inline-flex",
alignItems:"center", gap:4, minWidth:0}}><span style={{fontWeight:600, whiteSpace:"nowrap",
flexShrink:0}}>{j.id}</span><CoTag on={isCo(j)} /></span>
{j.moneyChip && j.bIds.moneyChip ? <button type="button" style={{...NO_BTN,
maxWidth:"100%"}} onClick={hitB(j.bIds.moneyChip)}><Status tone={j.paid ? "success" :
(j.overdueDays > 0 ? "danger" : "neutral")}>{j.moneyChip}</Status></button> : null}</div>
<div style={{...ln1, color:mut}}>{j.client}</div>
<div style={{...ln1, fontWeight:600}}>{j.shortTitle}</div>
{hasFlags ? <div style={{display:"flex", gap:3, flexWrap:"wrap", marginTop:4}}>
{j.unbilledChip && j.bIds.unbilledChip ? <button type="button" style={NO_BTN}
onClick={hitB(j.bIds.unbilledChip)}><Status tone="warning">{j.unbilledChip}</Status></button>
: null}
{j.overdueDays > 0 && j.bIds.overdue ? <button type="button" style={NO_BTN}
onClick={hitB(j.bIds.overdue)}><Status tone="danger">
{String(j.overdueDays) + " days overdue"}</Status>
</button> : null}
{j.chaseBadges ? j.chaseBadges.map((cb) => <Status key={cb} tone="warning">{cb}</Status>) : null}
{j.blocked ? <Status tone="danger">Blocked</Status> : null}
{j.stuck && !j.blocked && !j.overdueDays ? <Status tone="warning">Stuck</Status> : null}
{j.stageNote ? <Status tone="neutral">{j.stageNote}</Status> : null}
{j.afterHours ? <Status tone="neutral">After hours</Status> : null}
{j.needsEye.length > 0 ? <Status tone="warning">Needs your eye</Status> : null}
{j.hasDraftInvoice ? <Status tone="warning">Draft invoice waiting</Status> : null}
{(j.crDrafts || []).map((c, i) => <Status key={"c" + i} tone="warning">{c}</Status>)}</div> : null}
<div style={{...FX, gap:4, marginTop:4, color:mut}}>
<span style={{...ln1, flex:1, minWidth:0}}>{"Next: " + j.nextStep}</span>
{j.nextDueShort ? <span style={{flexShrink:0, whiteSpace:"nowrap",
fontSize:11}}>{j.nextDueShort}</span> : null}</div>
<div style={{...FX, gap:4, marginTop:4, fontSize:11, color:mut}}>
{mLink(j.progressShort, j.bIds.progress)}
<button type="button" style={detBtn(on)} aria-expanded={on}
aria-controls={detId} aria-label={detLbl} onClick={hitDet}>
{on ? "Hide -" : "Details +"}</button></div>
<div style={{height:4, width:"100%", background:trk, marginTop:3}}>
<div style={{height:"100%", width:String(j.pct) + "%", background:fil}} /></div>
{j.time && j.bIds.hours ? (
<div style={{...FX, gap:4, marginTop:4, fontSize:11, color:mut}} data-card-time={j.id}>
<span>{"Time: "}{mLink(j.time.totalLabel, j.bIds.hours)}</span>
{j.labourCost && j.bIds.labour_cost ? <span>{mLink(fmtDisp(j.labourCost),
j.bIds.labour_cost)}</span> : null}
</div>) : null}
{j.profit && j.bIds.profit ? (
<div style={{...FX, gap:4, marginTop:3, fontSize:11, color:mut}} data-card-profit={j.id}>
<span>{j.profit.label + ": "}{mLink(fmtDisp(j.profit.profit), j.bIds.profit)}</span></div>) : null}
{!on && (j.homeAppUrl || j.homeAppText) ? (
<div style={{marginTop:6, fontSize:11, color:mut}}>{j.homeAppUrl ? (
<a href={j.homeAppUrl} target="_blank" rel="noopener noreferrer" onClick={stopA}
data-card-home-link={j.id} style={haBtn}>{j.homeAppLinkLabel}</a>) : (
<span data-card-home-ref={j.id}>{j.homeAppText}</span>)}</div>) : null}
{cb ? <BreakdownBox b={cb} close={() => openB("")} compact={true} box={bdBox} mut={mut}
brd={brd} acc={acc} /> : null}
{on ? (<div id={detId} style={blk}>
<div style={{marginBottom:6}}><button type="button"
data-full-open={j.id} aria-label={"Full details for " + j.id + " " + j.client}
onClick={hitFull} style={{...detBtn(false), width:"100%", minHeight:34, color:acc,
borderColor:acc}}>Full details</button></div>
<div style={{fontWeight:600}}>{j.title}</div>
<div style={{color:mut}}><span>{ct}</span>
{j.clientPhone ? <span>{" | "}<a href={telHref} onClick={stopA}
style={lnk}>{j.clientPhone}</a></span> : null}
{j.clientEmail ? <span>{" | "}<a href={"mailto:" + j.clientEmail} onClick={stopA}
style={lnk}>{j.clientEmail}</a></span> : null}</div>
{j.siteAddress ? <div>{"Site: "}<a href={mapHref} target="_blank" rel="noreferrer"
onClick={stopA} style={lnk}>{j.siteAddress}</a></div> : null}
{j.jobFilesUrl ? <div><a href={j.jobFilesUrl} target="_blank"
rel="noreferrer" onClick={stopA} style={lnk}>Job files</a></div> : null}
{ds ? <div>{ds}</div> : null}
<div>{"Progress: "}{mLink(j.progress + " (" + String(j.pct) + "%)", j.bIds.progress)}</div>
{j.stageStuck && j.bIds.stage_days && j.daysInStage !== null && j.daysInStage !== undefined ? (
<div>{"Stage: "}{mLink(String(j.daysInStage) + " days in " + j.column, j.bIds.stage_days)}
</div>) : null}
{j.progressNote ? <div>{j.progressNote}</div> : null}
<div>{j.whyHere}</div>
{j.needsEye.length > 0 ? <div>{"Needs your eye: " + j.needsEye.join("; ")}</div> : null}
{j.stuckReasons && j.stuckReasons.length > 0 ? (
<div>{"Stuck: " + j.stuckReasons.join("; ")}</div>) : null}
<div>{"Next: " + j.nextStep + (j.nextDue ? " (" + j.nextDue + ")" : "")}</div>
{j.waitRows.length > 0 ? <div style={blk}><div style={{fontWeight:600}}>Waiting</div>
{j.waitRows.map((w) => <div key={w.id || w.wait}>{waitLine(w)}</div>)}</div> : null}
{j.notNeeded ? <div>{"Skipped steps: " + j.notNeeded}</div> : null}
{j.openChecks ? <div>{"Still to check: " + j.openChecks}</div> : null}
{j.quotes.length > 0 ? <div style={blk}>{j.quotes.map((x) => (
<div key={x.id + "-" + x.version}><div style={{fontWeight:600}}>{qHdr(x)}</div>
{x.assumptions ? <div>{"Assumptions: " + x.assumptions}</div> : null}
{x.linesMissing ? <div style={{color:mut}}>Line items still missing</div>
: x.lines.map((ln, i) => <div key={String(i)}>{"- " + lnTxt(ln, DATA.exSuffix)}</div>)}</div>))}
</div> : null}
{j.invoices.length > 0 ? <div style={blk}><div style={{fontWeight:600}}>Invoices</div>
{j.invoices.map((x, idx) => <div key={x.id + "-" + String(idx)} style={{marginTop:2}}>
{invTxt(x) + (x.sentOn ? " | sent " + x.sentOn : "") + (x.sentHow ? " (" + x.sentHow + ")" :
"")}</div>)}
</div> : null}
{j.payments.length > 0 ? <div style={blk}><div style={{fontWeight:600}}>Payments</div>
{j.payments.map((x) => <div key={x.id}>{"Pay " + x.id + ": " + fmtM(x.amount) + " on " +
x.invoiceId
+ (x.receivedOn ? " (" + x.receivedOn + ")" : "") + (x.howKnown ? " (" + x.howKnown + ")" : "")
+ (x.notes ? " - " + x.notes : "")}</div>)}</div> : null}
<div style={blk}>
<div>{"Sent invoiced: "}{mLink(fmtM(j.money.invoiced), j.bIds.invoiced)}{" | Received: "}
{mLink(fmtM(j.money.paid), j.bIds.paid)}
{j.money.credited && j.bIds.credits ? <>{" | Credits: "}{mLink("-" + fmtM(j.money.credited),
j.bIds.credits)}</> : null}
{" | Sent owing: "}{mLink(fmtM(j.money.owing), j.bIds.owing)}
{j.moneyTaxSuffix !== undefined ? j.moneyTaxSuffix : DATA.taxSuffix}</div>
{j.claimSchedule ? <div>{"Claim schedule: " + j.claimSchedule}</div> : null}
{j.stillToBill && j.bIds.still_to_bill ? <div>{"Still to bill: "}
{mLink(fmtM(j.stillToBill) + DATA.taxSuffix, j.bIds.still_to_bill)}</div> : null}
{j.quoted && j.bIds.quoted ? <div>{"Quoted: "}{mLink(fmtM(j.quoted) + DATA.taxSuffix,
j.bIds.quoted)}</div> : null}
{j.estCost && j.bIds.est_cost ? <div>{"Est cost: "}{mLink(fmtM(j.estCost) + DATA.taxSuffix,
j.bIds.est_cost)}</div> : null}
{j.receiptsCost && j.bIds.receipts_cost ? <div>{"Receipts: "}{mLink(fmtM(j.receiptsCost) +
DATA.taxSuffix, j.bIds.receipts_cost)}</div> : null}
{j.labourCost && j.bIds.labour_cost ? <div>{"Labour cost: "}{mLink(fmtM(j.labourCost),
j.bIds.labour_cost)}
{j.labourSourceLabel ? " (" + j.labourSourceLabel + ")" : ""}</div> : null}
{j.time && j.bIds.hours ? <div>{"Hours: "}{mLink(j.time.totalLabel, j.bIds.hours)}
{" (" + j.time.people.map((tp) => tp.label + " " + tp.hoursLabel).join(", ") + ")"}</div> : null}
{j.profit && j.bIds.profit ? <div>{j.profit.heading + ": "}{mLink(fmtM(j.profit.profit),
j.bIds.profit)}</div> : null}
{j.actualCost && j.bIds.actual_cost ? (<div>{(j.costMismatch ? "Cost mismatch (summed): "
: (j.costPartial ? "Recorded so far: " : "Actual cost: "))}
{mLink(fmtM(j.actualCost) + (j.costPartial && j.labourCost && !j.receiptsCost ? "" :
DATA.taxSuffix),
j.bIds.actual_cost)}{j.costMismatch
? " (saved total " + fmtM(j.typedActualCost || "") + " disagrees)"
: (j.costPartial && j.costMissing.length > 0
? " (missing: " + j.costMissing.join(", ") + ")" : "")}</div>)
: (j.costPartial ? <div style={{color:mut}}>
{"Recorded so far (missing: " + j.costMissing.join(", ") + ")"}</div> : null)}</div>
{j.notes ? <div style={blk}>{"Notes: " + j.notes}</div> : null}
{j.crewNote ? <div style={blk} data-exp-crew-note={j.id}>
{"Crew note (owner-only): " + j.crewNote}</div> : null}
{j.homeAppUrl || j.homeAppText ? (
<div style={{...blk, color:mut}}>{j.homeAppUrl ? (<a href={j.homeAppUrl} target="_blank"
rel="noopener noreferrer" onClick={stopA} data-exp-home-link={j.id}
style={haBtn}>{j.homeAppLinkLabel}</a>) : (
<span data-exp-home-ref={j.id}>{j.homeAppText}</span>)}</div>) : null}
<div style={{...blk, display:"flex", justifyContent:"flex-end"}}>
<button type="button" style={detBtn(true)} aria-expanded={true} aria-controls={detId}
aria-label={"Hide details for " + j.id + " " + j.client} onClick={hitDet}>Hide details -</button>
</div></div>) : null}</div>); };
K.TabRow =
function TabRow(p: { ls: string[]; on: string; set: (v: string) => void; top?: boolean; nm: string;
u: UI }) {
const { ls, on, set, top, u } = p;
return (<div role="tablist" aria-label={p.nm} data-tab-row={top ? "top" : "sub"}
```
