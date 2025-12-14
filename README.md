<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bible Verses</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; background:#f5f5f5; color:#333; }
    header { background:#8b0000; color:#fff; padding:16px; text-align:center; }
    nav { background:#eee; padding:10px; text-align:center; }
    nav a { margin:0 12px; text-decoration:none; font-weight:bold; color:#333; }
    nav a:hover { color:#8b0000; }
    .container { max-width:900px; margin:auto; padding:20px; }
    .verse { background:#fff; border-radius:8px; padding:14px; margin-bottom:10px; box-shadow:0 2px 6px rgba(0,0,0,.08); }
    .ref { font-weight:bold; color:#8b0000; margin-bottom:6px; }
    .controls { display:flex; gap:10px; margin:12px 0; flex-wrap:wrap; }
    button { padding:8px 12px; border:none; border-radius:6px; cursor:pointer; }
    button.primary { background:#8b0000; color:#fff; }
    button.secondary { background:#ddd; }
    input { padding:8px; border-radius:6px; border:1px solid #ccc; }
    footer { background:#8b0000; color:#fff; text-align:center; padding:10px; }
  </style>
</head>
<body>
  <header>
    <h1>Holy Bible</h1>
    <p>Simple website that can handle 1000+ verses</p>
  </header>  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
  </nav>  <div class="container" id="home">
    <h2>Home</h2>
    <p>This site is built to display a large number of verses (1000+). Use search and pages.</p><div class="controls">
  <input id="search" placeholder="Search (book, reference, word)" />
  <button class="primary" onclick="applySearch()">Search</button>
  <button class="secondary" onclick="prevPage()">Prev</button>
  <button class="secondary" onclick="nextPage()">Next</button>
</div>

<div id="verses"></div>
<p id="pageInfo"></p>

  </div>  <div class="container" id="about">
    <h2>About</h2>
    <p>This website uses a simple data file to load verses. You can add 1000 or more verses without changing the design.</p>
  </div>  <footer>
    <p>© 2025 Bible Website</p>
  </footer>  <script>
    // ===== VERSE DATA =====
    // Add as many verses as you want here (1000+)
    // Format: { ref: "Book Chapter:Verse", text: "Verse text" }
    const ALL_VERSES = [
{ ref: "Genesis 1:1", text: "In the beginning God created the heaven and the earth." },
{ ref: "Genesis 1:27", text: "So God created man in his own image." },
{ ref: "Genesis 2:7", text: "And the LORD God formed man of the dust of the ground." },
{ ref: "Exodus 14:14", text: "The LORD shall fight for you, and ye shall hold your peace." },
{ ref: "Leviticus 19:18", text: "Thou shalt love thy neighbour as thyself." },
{ ref: "Deuteronomy 6:5", text: "Thou shalt love the LORD thy God with all thine heart." },
{ ref: "Joshua 1:9", text: "Be strong and of a good courage; be not afraid." },
{ ref: "Judges 5:31", text: "Let them that love him be as the sun." },
{ ref: "Ruth 1:16", text: "Thy people shall be my people, and thy God my God." },
{ ref: "1 Samuel 16:7", text: "Man looketh on the outward appearance, but the LORD looketh on the heart." },

{ ref: "2 Samuel 22:2", text: "The LORD is my rock, and my fortress." },
{ ref: "1 Kings 8:61", text: "Let your heart therefore be perfect with the LORD." },
{ ref: "2 Chronicles 7:14", text: "If my people shall humble themselves, and pray." },
{ ref: "Nehemiah 8:10", text: "The joy of the LORD is your strength." },
{ ref: "Job 19:25", text: "For I know that my redeemer liveth." },

{ ref: "Psalm 1:1", text: "Blessed is the man that walketh not in the counsel of the ungodly." },
{ ref: "Psalm 23:1", text: "The LORD is my shepherd; I shall not want." },
{ ref: "Psalm 27:1", text: "The LORD is my light and my salvation; whom shall I fear?" },
{ ref: "Psalm 34:8", text: "O taste and see that the LORD is good." },
{ ref: "Psalm 46:1", text: "God is our refuge and strength." },
{ ref: "Psalm 51:10", text: "Create in me a clean heart, O God." },
{ ref: "Psalm 91:1", text: "He that dwelleth in the secret place of the most High." },
{ ref: "Psalm 119:105", text: "Thy word is a lamp unto my feet." },
{ ref: "Psalm 133:1", text: "Behold, how good and how pleasant it is for brethren to dwell together." },

{ ref: "Proverbs 3:5", text: "Trust in the LORD with all thine heart." },
{ ref: "Proverbs 4:23", text: "Keep thy heart with all diligence." },
{ ref: "Proverbs 16:3", text: "Commit thy works unto the LORD." },
{ ref: "Proverbs 18:10", text: "The name of the LORD is a strong tower." },

{ ref: "Ecclesiastes 3:1", text: "To every thing there is a season." },
{ ref: "Isaiah 9:6", text: "For unto us a child is born." },
{ ref: "Isaiah 40:31", text: "They that wait upon the LORD shall renew their strength." },
{ ref: "Isaiah 41:10", text: "Fear thou not; for I am with thee." },
{ ref: "Isaiah 53:5", text: "With his stripes we are healed." },

{ ref: "Jeremiah 1:5", text: "Before I formed thee in the belly I knew thee." },
{ ref: "Jeremiah 29:11", text: "For I know the thoughts that I think toward you." },
{ ref: "Lamentations 3:22", text: "It is of the LORD'S mercies that we are not consumed." },

{ ref: "Ezekiel 36:26", text: "A new heart also will I give you." },
{ ref: "Daniel 6:27", text: "He delivereth and rescueth." },

{ ref: "Micah 6:8", text: "What doth the LORD require of thee, but to do justly." },
{ ref: "Nahum 1:7", text: "The LORD is good, a strong hold in the day of trouble." },

{ ref: "Matthew 5:9", text: "Blessed are the peacemakers." },
{ ref: "Matthew 6:33", text: "Seek ye first the kingdom of God." },
{ ref: "Matthew 11:28", text: "Come unto me, all ye that labour." },
{ ref: "Matthew 28:20", text: "I am with you alway." },

{ ref: "Mark 10:27", text: "With God all things are possible." },
{ ref: "Luke 1:37", text: "For with God nothing shall be impossible." },

{ ref: "John 1:1", text: "In the beginning was the Word." },
{ ref: "John 3:16", text: "For God so loved the world." },
{ ref: "John 8:12", text: "I am the light of the world." },
{ ref: "John 14:6", text: "I am the way, the truth, and the life." },

{ ref: "Acts 16:31", text: "Believe on the Lord Jesus Christ." },
{ ref: "Romans 8:28", text: "All things work together for good." },
{ ref: "Romans 12:12", text: "Rejoicing in hope; patient in tribulation." },

{ ref: "1 Corinthians 13:13", text: "Faith, hope, charity, these three." },
{ ref: "2 Corinthians 5:7", text: "For we walk by faith, not by sight." },

{ ref: "Galatians 2:20", text: "I live by the faith of the Son of God." },
{ ref: "Ephesians 6:11", text: "Put on the whole armour of God." },
{ ref: "Philippians 4:13", text: "I can do all things through Christ." },

{ ref: "Colossians 3:23", text: "Whatsoever ye do, do it heartily." },
{ ref: "1 Thessalonians 5:16", text: "Rejoice evermore." },

{ ref: "Hebrews 11:1", text: "Faith is the substance of things hoped for." },
{ ref: "James 1:5", text: "If any of you lack wisdom, let him ask of God." },

{ ref: "1 Peter 5:7", text: "Casting all your care upon him." },
{ ref: "1 John 4:8", text: "God is love." },

{ ref: "Revelation 21:4", text: "God shall wipe away all tears." }
];

    const PAGE_SIZE = 10; // verses per page
    let page = 1;
    let filtered = [...ALL_VERSES];

    function render() {
      const start = (page - 1) * PAGE_SIZE;
      const end = start + PAGE_SIZE;
      const list = filtered.slice(start, end);
      const box = document.getElementById('verses');
      box.innerHTML = '';
      list.forEach(v => {
        const div = document.createElement('div');
        div.className = 'verse';
        div.innerHTML = `<div class="ref">${v.ref}</div><div>${v.text}</div>`;
        box.appendChild(div);
      });
      document.getElementById('pageInfo').innerText = `Page ${page} / ${Math.max(1, Math.ceil(filtered.length / PAGE_SIZE))}`;
    }

    function nextPage() {
      if (page * PAGE_SIZE < filtered.length) { page++; render(); }
    }

    function prevPage() {
      if (page > 1) { page--; render(); }
    }

    function applySearch() {
      const q = document.getElementById('search').value.toLowerCase();
      filtered = ALL_VERSES.filter(v => v.ref.toLowerCase().includes(q) || v.text.toLowerCase().includes(q));
      page = 1; render();
    }

    render();
  </script></body>
</html>
