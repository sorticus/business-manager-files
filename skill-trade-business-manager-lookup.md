{
  "skill_file": "skill-trade-business-manager-reference.md",
  "companion_skill_file": "skill-trade-business-manager-reference-2.md",
  "companion_skill_files": [
    "skill-trade-business-manager-reference.md",
    "skill-trade-business-manager-reference-2.md",
    "skill-trade-business-manager-reference-3.md"
  ],
  "line_base": "1-indexed lines of the skill body: line 1 is the first line after the closing --- line when the skill text starts with a --- frontmatter block, otherwise the first line of the file (see read_rule)",
  "read_rule": "A quiet chat or routine reads 0 bytes of this file. Read only start_byte through end_byte of the named span or line when that task is due. Never load the whole reference skill, and never load all of Message patterns for one line. Every start_byte, end_byte and line number counts from the start of the skill body: when the skill text starts with a --- frontmatter block (a saved app skill), byte 0 is the first byte and line 1 the first line after the closing --- line of that block; a plain body file with no frontmatter counts from its first byte and line 1. The size of the frontmatter never changes a number. saved_skill_names gives the saved skill name for each file name. When a skill names one of the 8 skills in local_files (by file name or saved skill name) and that skill is saved on this bot, read it as before. When it is not saved, read its local file in local_files.folder instead, with the same byte and line numbers (a plain body file: it counts from its first byte and line 1). Before reading a local file, check its SHA-256 against its sha256 in local_files. If the file is missing or does not match, download it from its url in local_files (no login) and check again; if it still does not match, do not use it: tell the owner in one line that the reference files could not be checked, and stop that task (never guess the text from memory). Never edit those local files, and never download them from any other URL.",
  "saved_skill_names": {
    "skill-trade-business-manager-reference.md": "trade-business-manager-reference",
    "skill-trade-business-manager-reference-2.md": "trade-business-manager-reference-2",
    "skill-trade-business-manager-reference-3.md": "trade-business-manager-reference-3"
  },
  "local_files": {
    "folder": "/workspace/business-manager-files/",
    "files": [
      {
        "file": "skill-trade-business-manager-reference.md",
        "saved_skill_name": "trade-business-manager-reference",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-reference.md",
        "sha256": "e6916f5c5a5d83f94e93b9cd9d5dfb1706f50156b7ca79bdd6faa7558d8f603c",
        "bytes": 93643
      },
      {
        "file": "skill-trade-business-manager-reference-2.md",
        "saved_skill_name": "trade-business-manager-reference-2",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-reference-2.md",
        "sha256": "33f0de6bff83557d42287e873ccdfbcc3b3692624541ed70985dc8e050690a34",
        "bytes": 92049
      },
      {
        "file": "skill-trade-business-manager-reference-3.md",
        "saved_skill_name": "trade-business-manager-reference-3",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-reference-3.md",
        "sha256": "2dbc07b62113e0b57ae7ec127beec71b798e17f92b9e6b97124e927157eddfba",
        "bytes": 36002
      },
      {
        "file": "skill-trade-business-manager-renderer-1.md",
        "saved_skill_name": "trade-business-manager-renderer-1",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-renderer-1.md",
        "sha256": "202c524bd78d2bd2bff5fc6d5d4c49e38b06a26a8f855f65ecc3fc5e5bdad2b6",
        "bytes": 93554
      },
      {
        "file": "skill-trade-business-manager-renderer-2.md",
        "saved_skill_name": "trade-business-manager-renderer-2",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-renderer-2.md",
        "sha256": "f33ea44e97dbddec1b2377611af3d36f75c4a5df3ce8d8267b28e4c2466e286d",
        "bytes": 93512
      },
      {
        "file": "skill-trade-business-manager-renderer-3.md",
        "saved_skill_name": "trade-business-manager-renderer-3",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-renderer-3.md",
        "sha256": "49a64b449473d8a6ef016515f352f307dd978eae7a46336c9da4148c5f0dadc6",
        "bytes": 93546
      },
      {
        "file": "skill-trade-business-manager-renderer-4.md",
        "saved_skill_name": "trade-business-manager-renderer-4",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-renderer-4.md",
        "sha256": "0abbf81dc015d12e4b74b633d86d7bf8dbf0fbf9eba245a6e1f722f7d362f579",
        "bytes": 93558
      },
      {
        "file": "skill-trade-business-manager-renderer-5.md",
        "saved_skill_name": "trade-business-manager-renderer-5",
        "url": "https://raw.githubusercontent.com/sorticus/business-manager-files/v1/skill-trade-business-manager-renderer-5.md",
        "sha256": "4f73691347e5c18d635a5c5a6cd5e0932873165e9416f6cf5fb2ed2a920b747b",
        "bytes": 93676
      }
    ]
  },
  "line_pointer_rule": "A pointer written \"Message patterns > <name>\" names the `lines` key <name>. When no key has that exact name, it names every key that starts with <name> followed by a comma or a space (a family, for example \"Unpaid check\"): read each of those lines and nothing else.",
  "sections": {
    "## Scores (one method, never guessed)": {
      "start_line": 2,
      "end_line": 14,
      "start_byte": 609,
      "end_byte": 12583
    },
    "## Quotes": {
      "start_line": 15,
      "end_line": 27,
      "start_byte": 12583,
      "end_byte": 25901
    },
    "## Getting paid": {
      "start_line": 28,
      "end_line": 45,
      "start_byte": 25901,
      "end_byte": 51898
    },
    "## Invoices and reminders": {
      "start_line": 46,
      "end_line": 54,
      "start_byte": 51898,
      "end_byte": 70082
    },
    "## Learning": {
      "start_line": 55,
      "end_line": 58,
      "start_byte": 70082,
      "end_byte": 75916
    },
    "## Message patterns": {
      "start_line": 59,
      "end_line": 125,
      "start_byte": 75916,
      "end_byte": 93643
    },
    "## Work days, work hours, send window": {
      "start_line": 2,
      "end_line": 6,
      "start_byte": 738,
      "end_byte": 1533,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Board display": {
      "start_line": 7,
      "end_line": 10,
      "start_byte": 1533,
      "end_byte": 16704,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Board Page tabs": {
      "start_line": 11,
      "end_line": 22,
      "start_byte": 16704,
      "end_byte": 23485,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Timesheets": {
      "start_line": 23,
      "end_line": 27,
      "start_byte": 23485,
      "end_byte": 31111,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Money integrity": {
      "start_line": 28,
      "end_line": 32,
      "start_byte": 31111,
      "end_byte": 36186,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Urgent mail": {
      "start_line": 33,
      "end_line": 47,
      "start_byte": 36186,
      "end_byte": 44578,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Old jobs and home apps": {
      "start_line": 48,
      "end_line": 50,
      "start_byte": 44578,
      "end_byte": 49575,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Working with a chief of staff bot (optional)": {
      "start_line": 51,
      "end_line": 53,
      "start_byte": 49575,
      "end_byte": 50184,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Routine prompts (create exactly these at setup step 12)": {
      "start_line": 54,
      "end_line": 101,
      "start_byte": 50184,
      "end_byte": 62559,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## Sheet template": {
      "start_line": 102,
      "end_line": 319,
      "start_byte": 62559,
      "end_byte": 92049,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "## GST and rounding": {
      "start_line": 2,
      "end_line": 15,
      "start_byte": 146,
      "end_byte": 3018,
      "skill_file": "skill-trade-business-manager-reference-3.md"
    },
    "## Repeat jobs": {
      "start_line": 16,
      "end_line": 31,
      "start_byte": 3018,
      "end_byte": 13597,
      "skill_file": "skill-trade-business-manager-reference-3.md"
    },
    "## Subcontractor bills": {
      "start_line": 32,
      "end_line": 48,
      "start_byte": 13597,
      "end_byte": 21855,
      "skill_file": "skill-trade-business-manager-reference-3.md"
    },
    "## Retention": {
      "start_line": 49,
      "end_line": 62,
      "start_byte": 21855,
      "end_byte": 29214,
      "skill_file": "skill-trade-business-manager-reference-3.md"
    },
    "## Board steps": {
      "start_line": 63,
      "end_line": 74,
      "start_byte": 29214,
      "end_byte": 36002,
      "skill_file": "skill-trade-business-manager-reference-3.md"
    }
  },
  "subsections": {
    "### Sync": {
      "start_line": 60,
      "end_line": 66,
      "start_byte": 52392,
      "end_byte": 54011,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "### Morning list": {
      "start_line": 67,
      "end_line": 73,
      "start_byte": 54011,
      "end_byte": 56517,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "### Daily money check": {
      "start_line": 74,
      "end_line": 80,
      "start_byte": 56517,
      "end_byte": 58160,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "### Send-window pickup": {
      "start_line": 81,
      "end_line": 87,
      "start_byte": 58160,
      "end_byte": 59148,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "### End-of-day sweep": {
      "start_line": 88,
      "end_line": 94,
      "start_byte": 59148,
      "end_byte": 60575,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "### Weekly check-and-improve": {
      "start_line": 95,
      "end_line": 101,
      "start_byte": 60575,
      "end_byte": 62559,
      "skill_file": "skill-trade-business-manager-reference-2.md"
    }
  },
  "spans": {
    "Confidence in words": {
      "start_line": 3,
      "end_line": 3,
      "start_byte": 647,
      "end_byte": 1389,
      "label": "Confidence in words"
    },
    "scores_filing": {
      "start_line": 4,
      "end_line": 6,
      "start_byte": 1389,
      "end_byte": 2573,
      "label": "scores_filing"
    },
    "scores_first_quote": {
      "start_line": 9,
      "end_line": 9,
      "start_byte": 4094,
      "end_byte": 4406,
      "label": "scores_first_quote"
    },
    "scores_sending_bar": {
      "start_line": 11,
      "end_line": 11,
      "start_byte": 4618,
      "end_byte": 6756,
      "label": "scores_sending_bar"
    },
    "scores_must_fill": {
      "start_line": 13,
      "end_line": 14,
      "start_byte": 8070,
      "end_byte": 12583,
      "label": "scores_must_fill"
    },
    "Auto-send": {
      "start_line": 17,
      "end_line": 17,
      "start_byte": 14976,
      "end_byte": 16073,
      "label": "Auto-send"
    },
    "quotes_ladder": {
      "start_line": 22,
      "end_line": 25,
      "start_byte": 22951,
      "end_byte": 25655,
      "label": "quotes_ladder"
    },
    "quotes_client_reply": {
      "start_line": 26,
      "end_line": 27,
      "start_byte": 25655,
      "end_byte": 25901,
      "label": "quotes_client_reply"
    },
    "invoices_finish": {
      "start_line": 48,
      "end_line": 48,
      "start_byte": 57399,
      "end_byte": 60673,
      "label": "invoices_finish"
    },
    "invoices_section": {
      "start_line": 49,
      "end_line": 54,
      "start_byte": 60673,
      "end_byte": 70082,
      "label": "invoices_section"
    },
    "getting_paid": {
      "start_line": 32,
      "end_line": 32,
      "start_byte": 29362,
      "end_byte": 32667,
      "label": "getting_paid"
    },
    "pnl_rules": {
      "start_line": 37,
      "end_line": 45,
      "start_byte": 41395,
      "end_byte": 51898,
      "label": "pnl_rules"
    },
    "Labour": {
      "start_line": 47,
      "end_line": 47,
      "start_byte": 51924,
      "end_byte": 57399,
      "label": "Labour"
    },
    "Channel": {
      "start_line": 12,
      "end_line": 12,
      "start_byte": 6756,
      "end_byte": 8070,
      "label": "Channel"
    },
    "Deposits": {
      "start_line": 33,
      "end_line": 33,
      "start_byte": 32667,
      "end_byte": 37771,
      "label": "Deposits"
    },
    "No charge and bad debts": {
      "start_line": 35,
      "end_line": 35,
      "start_byte": 39862,
      "end_byte": 41321,
      "label": "No charge and bad debts"
    },
    "Bills to pay": {
      "start_line": 41,
      "end_line": 41,
      "start_byte": 47525,
      "end_byte": 48639,
      "label": "Bills to pay"
    },
    "Business reminders": {
      "start_line": 42,
      "end_line": 42,
      "start_byte": 48639,
      "end_byte": 50654,
      "label": "Business reminders"
    },
    "Overtime": {
      "start_line": 44,
      "end_line": 45,
      "start_byte": 51249,
      "end_byte": 51898,
      "label": "Overtime"
    },
    "Finish invoice": {
      "start_line": 48,
      "end_line": 48,
      "start_byte": 57399,
      "end_byte": 60673,
      "label": "Finish invoice"
    },
    "Board display": {
      "start_line": 8,
      "end_line": 8,
      "start_byte": 1550,
      "end_byte": 14347,
      "label": "Board display",
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "Invoiced, Paid & Done detail": {
      "start_line": 9,
      "end_line": 10,
      "start_byte": 14347,
      "end_byte": 16704,
      "label": "Invoiced, Paid & Done detail",
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "Timesheets": {
      "start_line": 23,
      "end_line": 27,
      "start_byte": 23485,
      "end_byte": 31111,
      "label": "Timesheets",
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "Owner sent it": {
      "start_line": 166,
      "end_line": 166,
      "start_byte": 76489,
      "end_byte": 77168,
      "label": "Owner sent it",
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "Ambiguous payments": {
      "start_line": 30,
      "end_line": 30,
      "start_byte": 33636,
      "end_byte": 34630,
      "label": "Ambiguous payments",
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "Reminder draft ids": {
      "start_line": 148,
      "end_line": 148,
      "start_byte": 73060,
      "end_byte": 73791,
      "label": "Reminder draft ids",
      "skill_file": "skill-trade-business-manager-reference-2.md"
    },
    "learning": {
      "start_line": 55,
      "end_line": 58,
      "start_byte": 70082,
      "end_byte": 75916,
      "label": "learning",
      "section": "## Learning"
    },
    "repeat_jobs": {
      "start_line": 16,
      "end_line": 31,
      "start_byte": 3018,
      "end_byte": 13597,
      "skill_file": "skill-trade-business-manager-reference-3.md",
      "label": "repeat_jobs",
      "section": "## Repeat jobs"
    },
    "subcontractor_bills": {
      "start_line": 32,
      "end_line": 48,
      "start_byte": 13597,
      "end_byte": 21855,
      "skill_file": "skill-trade-business-manager-reference-3.md",
      "label": "subcontractor_bills",
      "section": "## Subcontractor bills"
    },
    "retention": {
      "start_line": 49,
      "end_line": 62,
      "start_byte": 21855,
      "end_byte": 29214,
      "skill_file": "skill-trade-business-manager-reference-3.md",
      "label": "retention",
      "section": "## Retention"
    }
  },
  "lines": {
    "Overdue reminder, GST": {
      "start_line": 61,
      "end_line": 61,
      "start_byte": 77710,
      "end_byte": 77843
    },
    "Overdue reminder, no GST": {
      "start_line": 62,
      "end_line": 62,
      "start_byte": 77843,
      "end_byte": 77947
    },
    "Unpaid check, GST": {
      "start_line": 63,
      "end_line": 63,
      "start_byte": 77947,
      "end_byte": 78218
    },
    "Unpaid check, no GST": {
      "start_line": 64,
      "end_line": 64,
      "start_byte": 78218,
      "end_byte": 78360
    },
    "Unpaid check after part payment, GST": {
      "start_line": 65,
      "end_line": 65,
      "start_byte": 78360,
      "end_byte": 78561
    },
    "Unpaid check after part payment, no GST": {
      "start_line": 66,
      "end_line": 66,
      "start_byte": 78561,
      "end_byte": 78773
    },
    "Quote follow-up, GST": {
      "start_line": 67,
      "end_line": 67,
      "start_byte": 78773,
      "end_byte": 78961
    },
    "Quote follow-up, no GST": {
      "start_line": 68,
      "end_line": 68,
      "start_byte": 78961,
      "end_byte": 79160
    },
    "Deposit request, GST": {
      "start_line": 69,
      "end_line": 69,
      "start_byte": 79160,
      "end_byte": 79302
    },
    "Deposit request, no GST": {
      "start_line": 70,
      "end_line": 70,
      "start_byte": 79302,
      "end_byte": 79455
    },
    "Progress claim, GST": {
      "start_line": 71,
      "end_line": 71,
      "start_byte": 79455,
      "end_byte": 79614
    },
    "Progress claim, no GST": {
      "start_line": 72,
      "end_line": 72,
      "start_byte": 79614,
      "end_byte": 79784
    },
    "Friendly heads-up before due, GST": {
      "start_line": 73,
      "end_line": 73,
      "start_byte": 79784,
      "end_byte": 79978
    },
    "Friendly heads-up before due, no GST": {
      "start_line": 74,
      "end_line": 74,
      "start_byte": 79978,
      "end_byte": 80183
    },
    "No pay link": {
      "start_line": 75,
      "end_line": 75,
      "start_byte": 80183,
      "end_byte": 80507
    },
    "Customer receipt, GST": {
      "start_line": 76,
      "end_line": 76,
      "start_byte": 80507,
      "end_byte": 80669
    },
    "Customer receipt, no GST": {
      "start_line": 77,
      "end_line": 77,
      "start_byte": 80669,
      "end_byte": 80864
    },
    "Unknown tax treatment": {
      "start_line": 78,
      "end_line": 78,
      "start_byte": 80864,
      "end_byte": 80989
    },
    "Sent confirmation": {
      "start_line": 79,
      "end_line": 79,
      "start_byte": 80989,
      "end_byte": 81207
    },
    "Cancelled follow-up": {
      "start_line": 80,
      "end_line": 80,
      "start_byte": 81207,
      "end_byte": 81356
    },
    "Owner taking over a call": {
      "start_line": 81,
      "end_line": 81,
      "start_byte": 81356,
      "end_byte": 81468
    },
    "Low capture, named client not on board": {
      "start_line": 82,
      "end_line": 82,
      "start_byte": 81468,
      "end_byte": 81747
    },
    "Quote validity / expiry": {
      "start_line": 83,
      "end_line": 83,
      "start_byte": 81747,
      "end_byte": 82062
    },
    "Send offer when channel unset": {
      "start_line": 84,
      "end_line": 84,
      "start_byte": 82062,
      "end_byte": 82187
    },
    "Copy-for-text handoff": {
      "start_line": 85,
      "end_line": 85,
      "start_byte": 82187,
      "end_byte": 82300
    },
    "Wrong sent invoice or quote": {
      "start_line": 86,
      "end_line": 86,
      "start_byte": 82300,
      "end_byte": 82555
    },
    "Undo filing repair preview": {
      "start_line": 87,
      "end_line": 87,
      "start_byte": 82555,
      "end_byte": 82691
    },
    "Done job archive ask": {
      "start_line": 88,
      "end_line": 88,
      "start_byte": 82691,
      "end_byte": 82984
    },
    "Reopened archived Done job offer": {
      "start_line": 89,
      "end_line": 89,
      "start_byte": 82984,
      "end_byte": 83169
    },
    "Owner-only crew note read-back and message approval": {
      "start_line": 90,
      "end_line": 90,
      "start_byte": 83169,
      "end_byte": 83450
    },
    "First-time Board Page link": {
      "start_line": 91,
      "end_line": 91,
      "start_byte": 83450,
      "end_byte": 83516
    },
    "Timesheet read-back": {
      "start_line": 92,
      "end_line": 92,
      "start_byte": 83516,
      "end_byte": 83709
    },
    "Hours with no job": {
      "start_line": 93,
      "end_line": 93,
      "start_byte": 83709,
      "end_byte": 83861
    },
    "First-use time-record guidance": {
      "start_line": 94,
      "end_line": 94,
      "start_byte": 83861,
      "end_byte": 84186
    },
    "Urgent mail alert": {
      "start_line": 95,
      "end_line": 95,
      "start_byte": 84186,
      "end_byte": 84630
    },
    "Urgent mail overflow": {
      "start_line": 96,
      "end_line": 96,
      "start_byte": 84630,
      "end_byte": 84766
    },
    "Owner-told overhead, payment date unknown": {
      "start_line": 97,
      "end_line": 97,
      "start_byte": 84766,
      "end_byte": 84932
    },
    "Owner-told overhead, paid date known": {
      "start_line": 98,
      "end_line": 98,
      "start_byte": 84932,
      "end_byte": 85074
    },
    "Connected app P&L unavailable": {
      "start_line": 99,
      "end_line": 99,
      "start_byte": 85074,
      "end_byte": 85243
    },
    "Weekly Money snapshot line": {
      "start_line": 100,
      "end_line": 100,
      "start_byte": 85243,
      "end_byte": 85461
    },
    "Ambiguous payment ask": {
      "start_line": 101,
      "end_line": 101,
      "start_byte": 85461,
      "end_byte": 85675
    },
    "Sheet-only credit note read-back": {
      "start_line": 102,
      "end_line": 102,
      "start_byte": 85675,
      "end_byte": 85943
    },
    "Unverified money notice": {
      "start_line": 103,
      "end_line": 103,
      "start_byte": 85943,
      "end_byte": 86198
    },
    "Daily payment reminder status line": {
      "start_line": 104,
      "end_line": 104,
      "start_byte": 86198,
      "end_byte": 86439
    },
    "Payment reminder show / approve / send / change / hold / skip": {
      "start_line": 105,
      "end_line": 105,
      "start_byte": 86439,
      "end_byte": 87283
    },
    "Payment reminders opt-in read-back": {
      "start_line": 106,
      "end_line": 106,
      "start_byte": 87283,
      "end_byte": 88050
    },
    "Stop payment reminders confirmation": {
      "start_line": 107,
      "end_line": 107,
      "start_byte": 88050,
      "end_byte": 88186
    },
    "Missing labour sell rate ask, GST / no GST": {
      "start_line": 108,
      "end_line": 108,
      "start_byte": 88186,
      "end_byte": 88491
    },
    "Keep-chasing choices": {
      "start_line": 109,
      "end_line": 109,
      "start_byte": 88491,
      "end_byte": 88833
    },
    "Customer cash receipt draft read-back": {
      "start_line": 110,
      "end_line": 110,
      "start_byte": 88833,
      "end_byte": 89257
    },
    "Invoice chase review on `chase_until`": {
      "start_line": 111,
      "end_line": 111,
      "start_byte": 89257,
      "end_byte": 89634
    },
    "Unclear Sheet edit ask": {
      "start_line": 112,
      "end_line": 112,
      "start_byte": 89634,
      "end_byte": 89769
    },
    "Rate proposal with evidence": {
      "start_line": 113,
      "end_line": 113,
      "start_byte": 89769,
      "end_byte": 90126
    },
    "Conflicting lessons side by side": {
      "start_line": 114,
      "end_line": 114,
      "start_byte": 90126,
      "end_byte": 90397
    },
    "Retire rate preview": {
      "start_line": 115,
      "end_line": 115,
      "start_byte": 90397,
      "end_byte": 90793
    },
    "Quote auto-send opt-in read-back": {
      "start_line": 116,
      "end_line": 116,
      "start_byte": 90793,
      "end_byte": 91350
    },
    "Quote auto-send early-morning prep": {
      "start_line": 117,
      "end_line": 117,
      "start_byte": 91350,
      "end_byte": 91683
    },
    "Quote auto-send pickup report": {
      "start_line": 118,
      "end_line": 118,
      "start_byte": 91683,
      "end_byte": 91903
    },
    "Quote auto-send held after change": {
      "start_line": 119,
      "end_line": 119,
      "start_byte": 91903,
      "end_byte": 92155
    },
    "Quote auto-send replaced by new version": {
      "start_line": 120,
      "end_line": 120,
      "start_byte": 92155,
      "end_byte": 92432
    },
    "Stop quote auto-send confirmation": {
      "start_line": 121,
      "end_line": 121,
      "start_byte": 92432,
      "end_byte": 92602
    },
    "Visit clash warning": {
      "start_line": 122,
      "end_line": 122,
      "start_byte": 92602,
      "end_byte": 92846
    },
    "Move visit preview": {
      "start_line": 123,
      "end_line": 123,
      "start_byte": 92846,
      "end_byte": 93092
    },
    "Stop handover": {
      "start_line": 124,
      "end_line": 124,
      "start_byte": 93092,
      "end_byte": 93642
    }
  },
  "routines": {
    "sync.md": [],
    "morning-list.md": [],
    "daily-money-check.md": [],
    "send-window-pickup.md": [],
    "end-of-day-sweep.md": [],
    "weekly-check.md": []
  },
  "routine_lines": {
    "daily-money-check.md": [
      "Unpaid check, GST",
      "Unpaid check, no GST",
      "Unpaid check after part payment, GST",
      "Unpaid check after part payment, no GST"
    ]
  },
  "routine_task_spans": {
    "sync.md": {
      "capture_to_score": [
        "scores_filing"
      ],
      "sheet_edit_detected": [
        "learning"
      ],
      "subbie_bill_open": [
        "subcontractor_bills"
      ]
    },
    "morning-list.md": {
      "quote_step_due": [
        "quotes_ladder",
        "quotes_client_reply"
      ],
      "weekly_money_in": [
        "getting_paid"
      ],
      "weekly_lesson_due": [
        "learning"
      ],
      "series_active": [
        "repeat_jobs"
      ],
      "retention_open": [
        "retention"
      ]
    },
    "daily-money-check.md": {
      "invoice_due": [
        "invoices_section"
      ],
      "quote_followup_due": [
        "quotes_ladder",
        "quotes_client_reply"
      ],
      "subbie_bill_open": [
        "subcontractor_bills"
      ],
      "retention_open": [
        "retention"
      ]
    },
    "send-window-pickup.md": {
      "send_due": [
        "scores_sending_bar",
        "scores_must_fill"
      ]
    },
    "end-of-day-sweep.md": {
      "final_due": [
        "invoices_finish"
      ],
      "series_visit_today": [
        "repeat_jobs"
      ]
    },
    "weekly-check.md": {
      "money_in": [
        "getting_paid"
      ],
      "lesson_due": [
        "learning"
      ],
      "series_active": [
        "repeat_jobs"
      ],
      "subbie_bill_open": [
        "subcontractor_bills"
      ],
      "retention_open": [
        "retention"
      ]
    }
  },
  "routine_task_lines": {
    "sync.md": {
      "urgent_mail_alert": [
        "Urgent mail alert",
        "Urgent mail overflow"
      ]
    },
    "morning-list.md": {
      "urgent_mail_alert": [
        "Urgent mail alert",
        "Urgent mail overflow"
      ]
    },
    "daily-money-check.md": {
      "invoice_due": [
        "Unpaid check, GST",
        "Unpaid check, no GST",
        "Unpaid check after part payment, GST",
        "Unpaid check after part payment, no GST"
      ],
      "quote_followup_due": [
        "Quote follow-up, GST",
        "Quote follow-up, no GST"
      ]
    }
  },
  "chat_task_spans": {
    "score_question": [
      "scores_first_quote"
    ],
    "pnl_question": [
      "pnl_rules"
    ],
    "learning_question": [
      "learning"
    ]
  },
  "conditional_sections": {
    "sync.md": {
      "capture_to_score": [
        "scores_filing"
      ],
      "sheet_edit_detected": [
        "learning"
      ],
      "subbie_bill_open": [
        "subcontractor_bills"
      ]
    },
    "morning-list.md": {
      "quote_step_due": [
        "quotes_ladder",
        "quotes_client_reply"
      ],
      "weekly_money_in": [
        "getting_paid"
      ],
      "weekly_lesson_due": [
        "learning"
      ],
      "series_active": [
        "repeat_jobs"
      ],
      "retention_open": [
        "retention"
      ]
    },
    "daily-money-check.md": {
      "invoice_due": [
        "invoices_section"
      ],
      "quote_followup_due": [
        "quotes_ladder",
        "quotes_client_reply"
      ],
      "subbie_bill_open": [
        "subcontractor_bills"
      ],
      "retention_open": [
        "retention"
      ]
    },
    "send-window-pickup.md": {
      "send_due": [
        "scores_sending_bar",
        "scores_must_fill"
      ]
    },
    "end-of-day-sweep.md": {
      "final_due": [
        "invoices_finish"
      ],
      "series_visit_today": [
        "repeat_jobs"
      ]
    },
    "weekly-check.md": {
      "money_in": [
        "getting_paid"
      ],
      "lesson_due": [
        "learning"
      ],
      "series_active": [
        "repeat_jobs"
      ],
      "subbie_bill_open": [
        "subcontractor_bills"
      ],
      "retention_open": [
        "retention"
      ]
    }
  }
}
