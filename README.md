import React, { useEffect, useMemo, useRef, useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { Gamepad2, Home, Info, BookOpenText, MessageCircleQuestion, Mail, Play, RefreshCw, Cpu, Recycle, Sparkles } from "lucide-react";
import Phaser from "phaser";

/**
 * RecycleHome.Edu — Single-file React app scaffold (fixed)
 * - Minor TypeScript/runtime fixes applied (see commit notes in header)
 */

// ---------- Shared UI Elements ----------
const routes = [
  { key: "home", label: "Home", icon: Home },
  { key: "about", label: "About Us", icon: Info },
  { key: "articles", label: "Articles/Blogs/News", icon: BookOpenText },
  { key: "faq", label: "FAQ", icon: MessageCircleQuestion },
  { key: "contact", label: "Contact", icon: Mail },
] as const;

type RouteKey = typeof routes[number]["key"];

const Container: React.FC<{ children: React.ReactNode }> = ({ children }) => (
  <div className="min-h-screen bg-gradient-to-b from-emerald-50 to-sky-50 text-slate-800">
    <header className="sticky top-0 z-30 backdrop-blur bg-white/70 border-b">
      <div className="max-w-6xl mx-auto px-4 py-3 flex items-center gap-3">
        <div className="flex items-center gap-2">
          <div className="w-9 h-9 rounded-2xl bg-emerald-500 grid place-items-center shadow-sm">
            <Recycle className="w-5 h-5 text-white" />
          </div>
          <div className="leading-tight">
            <div className="font-black tracking-tight text-lg">RecycleHome.Edu</div>
            <div className="text-xs text-slate-500 -mt-0.5">Eco learning • Game • Chatbot</div>
          </div>
        </div>
        <nav className="ml-auto flex items-center gap-1">
          {routes.map(({ key, label, icon: Icon }) => (
            <NavButton key={key} to={key as RouteKey} icon={<Icon className="w-4 h-4" />}>{label}</NavButton>
          ))}
        </nav>
      </div>
    </header>
    <main className="max-w-6xl mx-auto px-4 py-6">{children}</main>
    <footer className="border-t py-6 text-center text-sm text-slate-500">© {new Date().getFullYear()} RecycleHome.Edu — Made for students in SG</footer>
  </div>
);

// Client-side "router"
const useRoute = () => {
  const [route, setRoute] = useState<RouteKey>(() => (localStorage.getItem("rh.route") as RouteKey) || "home");
  useEffect(() => { localStorage.setItem("rh.route", route); }, [route]);
  return { route, setRoute };
};

const RouteContext = React.createContext<{ route: RouteKey; setRoute: (r: RouteKey) => void } | null>(null);

const NavButton: React.FC<{ to: RouteKey; icon?: React.ReactNode; children: React.ReactNode }> = ({ to, children, icon }) => {
  const ctx = React.useContext(RouteContext)!;
  const active = ctx.route === to;
  return (
    <button
      onClick={() => ctx.setRoute(to)}
      className={`px-3 py-2 rounded-xl text-sm font-medium flex items-center gap-2 transition shadow-sm ${active ? "bg-emerald-600 text-white" : "hover:bg-slate-100"}`}
    >
      {icon}{children}
    </button>
  );
};

// ---------- Articles: data + fetch hook ----------
export type Article = {
  id: string;
  title: string;
  source: string;
  url: string;
  image?: string;
  summary: string; // 100-150 chars
  fetchedAt: string; // ISO
};

// Seed demo content; replace by serverless /api/feeds in production
const seedArticles: Article[] = [
  {
    id: "a1",
    title: "How to rinse recyclables properly",
    source: "Recycle SG Guide",
    url: "https://example.com/guide/rinse",
    image: "https://images.unsplash.com/photo-1556228453-efd1a5f28b19?q=80&w=600&auto=format&fit=crop",
    summary: "Quick steps to empty, rinse and dry bottles and containers so they are ready for the blue bin without contamination.",
    fetchedAt: new Date().toISOString(),
  },
  {
    id: "a2",
    title: "E-waste drop-off points across Singapore",
    source: "SG E-waste Programme",
    url: "https://example.com/ewaste/locator",
    image: "https://images.unsplash.com/photo-1518770660439-4636190af475?q=80&w=600&auto=format&fit=crop",
    summary: "Find nearby collection bins for batteries, bulbs and old phones. E-waste never goes into the blue bin.",
    fetchedAt: new Date().toISOString(),
  },
  {
    id: "a3",
    title: "Can you recycle pizza boxes?",
    source: "Eco Mythbusters",
    url: "https://example.com/pizzabox",
    image: "https://images.unsplash.com/photo-1594007654729-407eedc4be65?q=80&w=600&auto=format&fit=crop",
    summary: "Greasy parts are not recyclable, but clean lids can be. Keep food out of the recycling stream to avoid contamination.",
    fetchedAt: new Date().toISOString(),
  },
];

async function fetchArticles(): Promise<Article[]> {
  // PRODUCTION: fetch from your serverless function that aggregates feeds
  // const res = await fetch('/api/feeds'); return await res.json();
  // DEMO: simulate network + rotate seed
  await new Promise(r => setTimeout(r, 500));
  return seedArticles.map((a) => ({ ...a, id: a.id + ":" + Date.now(), fetchedAt: new Date().toISOString() }));
}

// ---------- Eco-Survivor: Phaser 3 game ----------

class EcoScene extends Phaser.Scene {
  player!: Phaser.GameObjects.Arc;
  cursors!: Phaser.Types.Input.Keyboard.CursorKeys;
  enemies!: Phaser.GameObjects.Group;
  bullets!: Phaser.Physics.Arcade.Group;
  enemyBullets!: Phaser.Physics.Arcade.Group;
  lastFire = 0;
  score = 0;
  wave = 1;
  hp = 100;
  slimePatches!: Phaser.Physics.Arcade.Group;
  knowledgeQueue: string[] = [];
  skills: { recycleWhirl: boolean; plasticField: boolean; bioRay: boolean; detoxPulse: boolean } = { recycleWhirl: false, plasticField: false, bioRay: false, detoxPulse: false };
  lastSkillTick = 0;
  scoreText!: Phaser.GameObjects.Text;
  hpText!: Phaser.GameObjects.Text;
  waveText!: Phaser.GameObjects.Text;
  showing = false;

  constructor() { super("eco"); }

  create() {
    const { width, height } = this.scale;
    // Background grid
    const g = this.add.graphics();
    g.fillStyle(0xeafff1, 1); g.fillRect(0,0,width,height);
    g.lineStyle(1, 0xc7f9cc, 0.6);
    for (let x=0; x<width; x+=40) g.lineBetween(x,0,x,height);
    for (let y=0; y<height; y+=40) g.lineBetween(0,y,width,y);

    // Player
    this.player = this.add.circle(width/2, height/2, 14, 0x10b981).setStrokeStyle(3, 0x064e3b) as Phaser.GameObjects.Arc;
    this.physics.add.existing(this.player);

    // Groups
    this.bullets = this.physics.add.group({ classType: Phaser.GameObjects.Rectangle, runChildUpdate: true });
    this.enemyBullets = this.physics.add.group({ classType: Phaser.GameObjects.Rectangle, runChildUpdate: true });
    this.enemies = this.add.group();
    this.slimePatches = this.physics.add.group();

    // Input
    this.cursors = this.input.keyboard!.createCursorKeys();
    // WASD
    this.input.keyboard!.addKeys("W,A,S,D");

    // Collisions
    this.physics.add.overlap(this.bullets, this.enemies, (b: any, e: any) => {
      b.destroy();
      e.getData("onHit")?.();
    });
    this.physics.add.overlap(this.player as any, this.enemies, (_p: any, e: any) => {
      this.takeDamage(6);
      e.getData("onHitByPlayer")?.();
    });
    this.physics.add.overlap(this.player as any, this.enemyBullets, (_p: any, eb: any) => {
      this.takeDamage(8); eb.destroy();
    });
    this.physics.add.overlap(this.player as any, this.slimePatches, () => {
      (this.player.body as Phaser.Physics.Arcade.Body).drag.set(900);
    });

    // Waves
    this.time.addEvent({ delay: 1000, loop: true, callback: () => this.spawnWave() });

    // UI texts
    this.add.text(10, 8, "Eco-Survivor", { fontSize: "16px", color: "#065f46", fontStyle: "bold" });
    this.scoreText = this.add.text(10, 28, "Score: 0", { fontSize: "14px", color: "#0f766e" });
    this.hpText = this.add.text(10, 46, "HP: 100", { fontSize: "14px", color: "#0f766e" });
    this.waveText = this.add.text(10, 64, "Wave: 1", { fontSize: "14px", color: "#0f766e" });

    // Load skills from localStorage
    try {
      const saved = JSON.parse(localStorage.getItem("rh.skills") || "null");
      if (saved) this.skills = { ...this.skills, ...saved };
    } catch {}
  }

  takeDamage(n: number) {
    this.hp = Math.max(0, this.hp - n); this.hpText.setText(`HP: ${this.hp}`);
    if (this.hp <= 0) this.gameOver();
  }

  gameOver() {
    const best = Number(localStorage.getItem("rh.bestWave") || 0);
    if (this.wave > best) localStorage.setItem("rh.bestWave", String(this.wave));
    this.scene.pause();
    const { width, height } = this.scale;
    const panel = this.add.rectangle(width/2, height/2, 320, 200, 0xffffff, 0.95).setStrokeStyle(2, 0x94a3b8);
    this.add.text(width/2, height/2 - 60, "Game Over", { fontSize: "24px", color: "#0f172a" }).setOrigin(0.5);
    this.add.text(width/2, height/2 - 20, `Waves Survived: ${this.wave}`, { fontSize: "16px", color: "#334155" }).setOrigin(0.5);
    this.add.text(width/2, height/2 + 10, `Best: ${Math.max(best, this.wave)}`, { fontSize: "14px", color: "#334155" }).setOrigin(0.5);
    const btn = this.add.text(width/2, height/2 + 60, "Restart", { fontSize: "16px", color: "#047857" }).setOrigin(0.5).setInteractive({ useHandCursor: true });
    btn.on("pointerdown", () => this.scene.restart());
  }

  spawnWave() {
    // Spawn logic grows with wave
    const count = Math.min(5 + this.wave, 30);
    for (let i=0;i<count;i++) {
      const type = Phaser.Math.RND.pick(["plaslick","orgunk","toxicore","papercut"]);
      this.spawnEnemy(type as any);
    }
    this.wave++;
    this.waveText.setText(`Wave: ${this.wave}`);
    if ((this.wave-1) % 3 === 0) this.enqueueKnowledgeCard();
  }

  spawnEnemy(type: "plaslick"|"orgunk"|"toxicore"|"papercut") {
    const { width, height } = this.scale;
    const x = Phaser.Math.Between(0, width);
    const y = Phaser.Math.Between(0, height);
    // avoid spawning too close to player
    if (Phaser.Math.Distance.Between(x, y, this.player.x, this.player.y) < 80) return;

    let enemy: Phaser.GameObjects.GameObject & any;
    if (type === "plaslick") {
      // fast plastic bottle swarm
      // add.star may not be in TS defs — cast to any to call it safely
      const e = (this.add as any).star?.(x, y, 5, 6, 12, 0x60a5fa) ?? this.add.circle(x, y, 10, 0x60a5fa);
      (e as any).setStrokeStyle?.(2, 0x1d4ed8);
      this.physics.add.existing(e);
      e.typeName = "Plaslick";
      e.speed = 90;
      e.hp = 18;
      enemy = e;
    } else if (type === "orgunk") {
      // slimy organic blob
      const e = this.add.circle(x, y, 12, 0x84cc16).setStrokeStyle(2, 0x3f6212);
      this.physics.add.existing(e);
      e.typeName = "Orgunk";
      e.speed = 55;
      e.hp = 28;
      enemy = e;
    } else if (type === "toxicore") {
      // battery core with arcs
      const e = this.add.rectangle(x, y, 18, 14, 0xf59e0b).setStrokeStyle(3, 0x92400e);
      this.physics.add.existing(e);
      e.typeName = "Toxicore";
      e.speed = 50;
      e.hp = 35;
      enemy = e;
    } else {
      // papercut: triangle fallback (some Phaser versions don't type triangle on factory)
      const e = (this.add as any).triangle?.(x, y, 0, 16, 8, 0, 16, 16, 0xffffff) ?? this.add.circle(x, y, 8, 0xffffff);
      (e as any).setStrokeStyle?.(2, 0x334155);
      this.physics.add.existing(e);
      e.typeName = "Papercut";
      e.speed = 60;
      e.hp = 20;
      enemy = e;
    }

    (enemy.body as Phaser.Physics.Arcade.Body).setCollideWorldBounds(true);
    enemy.setData("onHit", () => {
      enemy.hp -= 12;
      if (this.skills.bioRay && enemy.typeName === "Orgunk") enemy.hp -= 10; // extra damage
      if (enemy.hp <= 0) this.killEnemy(enemy);
    });
    enemy.setData("onHitByPlayer", () => {
      // slight knockback
      const dx = enemy.x - this.player.x, dy = enemy.y - this.player.y;
      // ensure velocity vector operations type-checked at runtime via any
      (enemy.body as any).velocity.set(dx, dy);
      (enemy.body as any).velocity.normalize?.();
      (enemy.body as any).velocity.scale?.(60);
    });

    this.enemies.add(enemy);
  }

  killEnemy(enemy: any) {
    this.score += 5; this.scoreText.setText(`Score: ${this.score}`);
    // death effects
    if (enemy.typeName === "Orgunk") {
      const slime = this.add.rectangle(enemy.x, enemy.y, 30, 18, 0x94d82d, 0.6); // slows
      this.physics.add.existing(slime);
      (slime.body as Phaser.Physics.Arcade.Body).immovable = true;
      this.slimePatches.add(slime);
      this.time.delayedCall(4000, () => slime.destroy());
    } else if (enemy.typeName === "Toxicore") {
      // radial explosion; also clears electric arcs (flavor)
      const circle = this.add.circle(enemy.x, enemy.y, 60, 0xfde68a, 0.4);
      this.time.delayedCall(200, () => circle.destroy());
      // damage player if close
      if (Phaser.Math.Distance.Between(enemy.x, enemy.y, this.player.x, this.player.y) < 60) this.takeDamage(16);
    }

    enemy.destroy();
  }

  // Phaser scene lifecycle uses `update`, not preUpdate
  update(time: number, delta: number) {
    // Movement
    const body = this.player.body as Phaser.Physics.Arcade.Body;
    const speedBase = 140;
    const keys = this.input.keyboard!.addKeys("W,A,S,D") as any;
    let vx = 0, vy = 0;
    if (keys.A?.isDown || this.cursors.left?.isDown) vx -= 1;
    if (keys.D?.isDown || this.cursors.right?.isDown) vx += 1;
    if (keys.W?.isDown || this.cursors.up?.isDown) vy -= 1;
    if (keys.S?.isDown || this.cursors.down?.isDown) vy += 1;
    const speed = (this.skills.plasticField ? 1.1 : 1.0) * speedBase;
    body.setVelocity(vx * speed, vy * speed);
    if (vx === 0 && vy === 0) body.setVelocity(0,0);
    body.drag.set(0);

    // Auto fire: "throw recycle bin" toward nearest enemy
    if (time - this.lastFire > 350) {
      this.lastFire = time;
      const nearest = this.getNearestEnemy();
      if (nearest) this.fireAt(nearest);
    }

    // Enemies track player; Papercut fires projectiles
    this.enemies.getChildren().forEach((enemy: any) => {
      const eb = enemy.body as Phaser.Physics.Arcade.Body;
      const angle = Phaser.Math.Angle.Between(enemy.x, enemy.y, this.player.x, this.player.y);
      eb.setVelocity(Math.cos(angle) * enemy.speed, Math.sin(angle) * enemy.speed);
      if (enemy.typeName === "Papercut" && Math.random() < 0.01) this.firePaper(enemy);
    });

    // Passive skills
    if (this.skills.recycleWhirl && time - this.lastSkillTick > 800) {
      this.lastSkillTick = time;
      this.whirl();
    }
    if (this.skills.detoxPulse && Math.random() < 0.003) {
      this.detox();
    }
  }

  getNearestEnemy(): any | null {
    let nearest: any = null; let best = 1e9;
    this.enemies.getChildren().forEach((e: any) => {
      const d = Phaser.Math.Distance.Between(e.x, e.y, this.player.x, this.player.y);
      if (d < best) { best = d; nearest = e; }
    });
    return nearest;
  }

  fireAt(target: any) {
    const angle = Phaser.Math.Angle.Between(this.player.x, this.player.y, target.x, target.y);
    const rect = this.add.rectangle(this.player.x, this.player.y, 12, 8, 0x10b981).setStrokeStyle(2, 0x065f46);
    this.physics.add.existing(rect);
    const rb = rect.body as Phaser.Physics.Arcade.Body;
    rb.setVelocity(Math.cos(angle) * 300, Math.sin(angle) * 300);
    this.bullets.add(rect);
    this.time.delayedCall(1200, () => rect.destroy());
  }

  firePaper(enemy: any) {
    const angle = Phaser.Math.Angle.Between(enemy.x, enemy.y, this.player.x, this.player.y);
    const rect = this.add.rectangle(enemy.x, enemy.y, 8, 2, 0x334155);
    this.physics.add.existing(rect);
    const rb = rect.body as Phaser.Physics.Arcade.Body;
    rb.setVelocity(Math.cos(angle) * 260, Math.sin(angle) * 260);
    this.enemyBullets.add(rect);
    this.time.delayedCall(1200, () => rect.destroy());
  }

  whirl() {
    // rotating recycle icon blades knocking back enemies
    const cx = this.player.x, cy = this.player.y;
    const blades: Phaser.GameObjects.Arc[] = [];
    for (let i=0;i<3;i++) {
      const a = this.add.arc(cx, cy, 24+i*2, Phaser.Math.DegToRad(i*120), Phaser.Math.DegToRad(i*120+60), false, 0x059669, 0.5) as any;
      blades.push(a);
      this.time.delayedCall(500, () => a.destroy());
    }
    this.enemies.getChildren().forEach((e:any) => {
      if (Phaser.Math.Distance.Between(e.x, e.y, cx, cy) < 36) {
        e.getData("onHit")?.();
        const eb = e.body as Phaser.Physics.Arcade.Body;
        const ang = Phaser.Math.Angle.Between(cx, cy, e.x, e.y);
        (eb as any).velocity.set(Math.cos(ang)*-120, Math.sin(ang)*-120);
      }
    });
  }

  detox() {
    // pulse clears nearby Toxicore bullets / stuns toxicore
    const pulse = this.add.circle(this.player.x, this.player.y, 70, 0xa7f3d0, 0.35);
    this.time.delayedCall(200, () => pulse.destroy());
    this.enemyBullets.getChildren().forEach((b:any)=>{
      if (Phaser.Math.Distance.Between(b.x, b.y, this.player.x, this.player.y) < 70) b.destroy();
    });
  }

  enqueueKnowledgeCard() {
    const cards = [
      "You used Plastic Compression — real MRFs compact plastics into bales before reprocessing.",
      "Bio-Decomposition Ray — organics belong in general waste unless a food-waste stream exists.",
      "Detox Pulse — batteries and bulbs are e-waste: take them to e-waste bins, not blue bins.",
      "Recycle Whirl — keep recyclables empty, rinse, and dry to avoid contamination.",
    ];
    this.knowledgeQueue.push(cards[Math.floor(Math.random()*cards.length)]);
    this.showKnowledgeCard();
  }

  showKnowledgeCard() {
    if (this.showing || this.knowledgeQueue.length === 0) return;
    this.showing = true; this.scene.pause();
    const { width, height } = this.scale;
    const panel = this.add.rectangle(width/2, height/2, 380, 200, 0xffffff, 0.97).setStrokeStyle(2, 0x94a3b8);
    const txt = this.add.text(width/2, height/2 - 30, "Knowledge Card", { fontSize: "18px", color: "#111827", fontStyle: "bold" }).setOrigin(0.5);
    const body = this.add.text(width/2, height/2 + 0, this.knowledgeQueue.shift()!, { fontSize: "14px", color: "#334155", align: "center", wordWrap: { width: 320 } }).setOrigin(0.5);
    const btn = this.add.text(width/2, height/2 + 60, "Continue", { fontSize: "16px", color: "#047857" }).setOrigin(0.5).setInteractive({ useHandCursor: true });
    btn.on("pointerdown", () => { panel.destroy(); txt.destroy(); body.destroy(); btn.destroy(); this.showing = false; this.scene.resume(); });

    // Unlock a skill every card
    const order = ["recycleWhirl","plasticField","bioRay","detoxPulse"] as const;
    for (const key of order) {
      if (!this.skills[key]) { this.skills[key] = true; break; }
    }
    localStorage.setItem("rh.skills", JSON.stringify(this.skills));
  }
}

const PhaserGame: React.FC = () => {
  const ref = useRef<HTMLDivElement>(null);
  const [ready, setReady] = useState(false);

  useEffect(() => {
    if (!ref.current) return;
    const config: Phaser.Types.Core.GameConfig = {
      type: Phaser.AUTO,
      width: Math.min(800, window.innerWidth - 40),
      height: 480,
      parent: ref.current,
      physics: { default: "arcade", arcade: { debug: false } },
      scene: [EcoScene],
      backgroundColor: "#f0fdf4",
    };
    const game = new Phaser.Game(config);
    setReady(true);
    return () => { game.destroy(true); };
  }, []);

  return (
    <div className="grid gap-3">
      <div className="text-sm text-slate-600">Use <b>WASD/Arrow keys</b> to move. Auto-throws <b>recycle bins</b>. Survive waves, learn from <b>Knowledge Cards</b>. Progress saved locally.</div>
      <div ref={ref} className="rounded-2xl overflow-hidden border shadow-sm bg-white" />
    </div>
  );
};

// ---------- Chatbot: floating widget ----------

type ChatMsg = { role: "user"|"assistant"; content: string };

const sgRules = {
  guides: [
    "Blue bin takes clean Paper, Metal, Plastic, Glass. No food, no liquids.",
    "E-waste (phones, batteries, bulbs) → dedicated e-waste points, not blue bins.",
    "Greasy/soiled paper and food-stained packaging are not recyclable.",
    "Rinse and dry bottles/containers before recycling.",
  ],
  classify(item: string) {
    const x = item.toLowerCase();
    if (/battery|batteries|powerbank|bulb|lamp|phone|laptop|charger/.test(x)) return "E-waste: bring to e-waste collection (not the blue bin).";
    if (/pizza box/.test(x)) return "If greasy: not recyclable. Clean lid may be recyclable.";
    if (/paper|cardboard|newspaper|magazine/.test(x)) return "Paper (clean & dry): yes in blue bin.";
    if (/plastic|bottle|container/.test(x)) return "Plastic (empty, rinse, dry): yes in blue bin.";
    if (/glass|jar/.test(x)) return "Glass (clean): yes in blue bin.";
    if (/metal|can|aluminium|aluminum|tin/.test(x)) return "Metal cans (clean): yes in blue bin.";
    if (/food|leftover|banana|peel|egg|shell/.test(x)) return "Food waste: general waste unless a food-waste programme exists.";
    if (/clothes|textile|fabric/.test(x)) return "Textiles: donate or textile bins (not blue bin).";
    return "Not sure. If it’s clean paper/metal/plastic/glass → blue bin; electronics → e-waste; otherwise general waste.";
  }
};

const dailyTips = [
  "Bring a bottle; skip single-use cups.",
  "Empty, rinse, dry before recycling.",
  "Keep e-waste separate; use drop-off points.",
  "Choose products with less packaging.",
  "Repair before you replace.",
];

const ChatbotWidget: React.FC = () => {
  const [open, setOpen] = useState(false);
  const [drag, setDrag] = useState<any>({ x: 16, y: 16, dx: 0, dy: 0, dragging: false });
  const [msgs, setMsgs] = useState<ChatMsg[]>([{ role: "assistant", content: "Hi! Ask me about recycling in Singapore or type an item to classify (e.g., 'old phone')." }]);
  const [input, setInput] = useState("");

  const onMouseDown = (e: React.MouseEvent) => {
    setDrag({ ...drag, dragging: true, dx: e.clientX - drag.x, dy: e.clientY - drag.y });
  };
  const onMouseMove = (e: React.MouseEvent) => {
    if (!drag.dragging) return;
    setDrag((prev: any) => ({
      ...prev,
      x: e.clientX - prev.dx,
      y: e.clientY - prev.dy
    }));
  };
  const onMouseUp = () => setDrag({ ...drag, dragging: false });

  async function send() {
    const q = input.trim(); if (!q) return; setInput("");
    setMsgs(m => [...m, { role: "user", content: q }]);

    // 1) Lightweight rules for instant guidance
    const quick = classifyOrFaq(q);
    if (quick) {
      setMsgs(m => [...m, { role: "assistant", content: quick }]);
      return;
    }

    // 2) Optional: forward to backend LLM (replace with your API)
    try {
      // const res = await fetch('/api/chat', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ messages: [...msgs, { role: 'user', content: q }] }) });
      // const data = await res.json();
      // setMsgs(m => [...m, { role: 'assistant', content: data.reply }]);
      // Demo fallback
      setMsgs(m => [...m, { role: "assistant", content: "Thanks! (Demo) I couldn’t reach the AI backend. Here’s a tip: " + sgRules.guides[Math.floor(Math.random()*sgRules.guides.length)] }]);
    } catch (e) {
      setMsgs(m => [...m, { role: "assistant", content: "Network error. Try again later." }]);
    }
  }

  function classifyOrFaq(q: string): string | null {
    const l = q.toLowerCase();
    if (/(hi|hello|hey)\b/.test(l)) return "Hello! I can classify items (e.g., 'pizza box', 'battery') or answer recycling FAQs for SG.";
    if (/\b(classify|where do i throw|which bin|recycle|blue bin)\b/.test(l)) return "Tell me the item name, e.g., 'old phone', 'glass jar'.";
    if (/\b(old phone|battery|bulb|lamp|powerbank|charger|laptop)\b/.test(l)) return sgRules.classify(l);
    if (/\b(pizza box|plastic bottle|glass jar|aluminium can|aluminum can|newspaper|cardboard|food waste|banana peel)\b/.test(l)) return sgRules.classify(l);
    if (/\btip\b|\bidea\b/.test(l)) return "Try this: " + dailyTips[Math.floor(Math.random()*dailyTips.length)];
    if (/\bcontact\b|\bhelp\b|\bsupport\b/.test(l)) return "For detailed enquiries, use the Contact form — I’ll prefill it for you if you like.";
    if (/\bfaq\b/.test(l)) return "Open the FAQ page for common questions. I’m here if you need more.";
    return null;
  }

  return (
    <div
      className="fixed z-40"
      style={{ left: drag.x, bottom: drag.y, right: 'auto' }}
      onMouseMove={onMouseMove}
      onMouseUp={onMouseUp}
    >
      <AnimatePresence>
        {open && (
          <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0, y: 10 }}
            className="w-80 h-96 rounded-2xl shadow-xl border bg-white overflow-hidden flex flex-col">
            <div onMouseDown={onMouseDown} className="px-3 py-2 bg-emerald-600 text-white cursor-move flex items-center gap-2">
              <Cpu className="w-4 h-4" /> <span className="font-semibold">Recycle Bot</span>
              <span className="text-xs ml-auto opacity-80">Drag me</span>
            </div>
            <div className="flex-1 p-3 space-y-2 overflow-y-auto">
              {msgs.map((m, i) => (
                <div key={i} className={`text-sm ${m.role === 'assistant' ? 'bg-emerald-50 border border-emerald-100' : 'bg-slate-50 border'} p-2 rounded-xl`}>{m.content}</div>
              ))}
            </div>
            <div className="p-2 border-t flex items-center gap-2">
              <input value={input} onChange={e=>setInput(e.target.value)} onKeyDown={e=>e.key==='Enter'&&send()} placeholder="Ask me anything…" className="flex-1 px-3 py-2 rounded-xl border focus:outline-none focus:ring focus:ring-emerald-300" />
              <button onClick={send} className="px-3 py-2 rounded-xl bg-emerald-600 text-white font-semibold">Send</button>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
      <button onClick={()=>setOpen(o=>!o)} className="rounded-full shadow-lg border bg-white w-12 h-12 grid place-items-center">
        <MessageCircleQuestion className="w-6 h-6 text-emerald-700" />
      </button>
    </div>
  );
};

// ---------- Pages ----------

const HomePage: React.FC<{ onPlay: ()=>void; articles: Article[] }>
= ({ onPlay, articles }) => {
  return (
    <div className="grid lg:grid-cols-3 gap-6 items-start">
      <div className="lg:col-span-2 grid gap-4">
        <div className="rounded-3xl border bg-white p-6 shadow-sm">
          <div className="flex items-center gap-3 mb-3">
            <Gamepad2 className="w-6 h-6 text-emerald-700" />
            <h2 className="text-xl font-black">Eco-Survivor</h2>
          </div>
          <p className="text-slate-600 mb-4">Survive waves of trash monsters using recycling-themed skills. Learn a fact at the end of each wave!</p>
          <button onClick={onPlay} className="px-5 py-3 rounded-2xl bg-emerald-600 text-white font-semibold inline-flex items-center gap-2">
            <Play className="w-4 h-4" /> Play the Game
          </button>
        </div>

        <div className="rounded-3xl border bg-white p-6 shadow-sm">
          <div className="flex items-center gap-3 mb-3">
            <BookOpenText className="w-6 h-6 text-emerald-700" />
            <h2 className="text-xl font-black">Latest Articles</h2>
          </div>
          <div className="grid md:grid-cols-3 gap-4">
            {articles.slice(0,3).map(a => <ArticleCard key={a.id} a={a} />)}
          </div>
        </div>
      </div>

      <div className="rounded-3xl border bg-white p-6 shadow-sm lg:sticky lg:top-24">
        <div className="flex items-center gap-3 mb-3">
          <Sparkles className="w-6 h-6 text-emerald-700" />
          <h2 className="text-xl font-black">Daily Eco Tip</h2>
        </div>
        <p className="text-slate-700 text-sm">{dailyTips[Math.floor(Math.random()*dailyTips.length)]}</p>
        <div className="text-xs text-slate-500 mt-2">From Chatbot</div>
      </div>
    </div>
  );
};

const AboutPage: React.FC = () => (
  <div className="rounded-3xl border bg-white p-6 shadow-sm space-y-4">
    <h2 className="text-2xl font-black flex items-center gap-2"><Info className="w-5 h-5 text-emerald-700"/> About Us</h2>
    <p>Our mission is simple: make environmental education fun and effective for the next generation in Singapore. We blend a fast-paced survival game, a helpful AI chatbot, and an auto-updated news feed to build everyday recycling habits.</p>
  </div>
);

const ArticlesPage: React.FC<{ articles: Article[], onRefresh: ()=>void, lastFetched?: string }>
= ({ articles, onRefresh, lastFetched }) => (
  <div className="space-y-4">
    <div className="flex items-center gap-3">
      <h2 className="text-2xl font-black flex items-center gap-2"><BookOpenText className="w-6 h-6 text-emerald-700"/> Articles / Blogs / News</h2>
      <button onClick={onRefresh} className="ml-auto px-3 py-2 rounded-xl bg-emerald-600 text-white inline-flex items-center gap-2"><RefreshCw className="w-4 h-4"/> Refresh</button>
    </div>
    <div className="text-sm text-slate-600">Auto-updates can be scheduled server-side every 24 hours. Cards open original sources in a new tab to respect copyrights.</div>
    <div className="grid md:grid-cols-3 gap-4">
      {articles.map(a => <ArticleCard key={a.id} a={a} />)}
    </div>
    {lastFetched && <div className="text-xs text-slate-500">Last fetched: {new Date(lastFetched).toLocaleString()}</div>}
  </div>
);

const ArticleCard: React.FC<{ a: Article }> = ({ a }) => (
  <a href={a.url} target="_blank" rel="noreferrer" className="group rounded-2xl overflow-hidden border bg-white hover:shadow-md transition grid">
    {a.image && <div className="h-36 bg-slate-100" style={{ backgroundImage: `url(${a.image})`, backgroundSize: 'cover', backgroundPosition: 'center' }} />}
    <div className="p-4 grid gap-2">
      <div className="text-sm text-emerald-700 font-semibold">{a.source}</div>
      <div className="font-bold leading-snug group-hover:underline">{a.title}</div>
      <div className="text-sm text-slate-600">{a.summary}</div>
      <div className="text-xs text-slate-500">Fetched: {new Date(a.fetchedAt).toLocaleDateString()}</div>
    </div>
  </a>
);

const FAQPage: React.FC = () => (
  <div className="rounded-3xl border bg-white p-6 shadow-sm space-y-4">
    <h2 className="text-2xl font-black flex items-center gap-2"><MessageCircleQuestion className="w-5 h-5 text-emerald-700"/> FAQ</h2>
    <div className="space-y-3">
      <FaqItem q="What goes into the blue bin?" a="Clean paper, metal, plastic and glass — empty, rinse, and dry."/>
      <FaqItem q="Where do I throw old phones or batteries?" a="E-waste collection points (not the blue bin)."/>
      <FaqItem q="Do greasy food boxes go into recycling?" a="No. Food-soiled items are general waste. Clean parts may be recyclable."/>
      <FaqItem q="Is an account required?" a="No login — your game progress is saved in your browser only."/>
    </div>
    <div className="text-sm text-slate-600">The chatbot is embedded at the bottom right on every page for quick Q&A.</div>
  </div>
);

const FaqItem: React.FC<{ q: string; a: string }> = ({ q, a }) => (
  <div className="rounded-xl border p-4">
    <div className="font-semibold">{q}</div>
    <div className="text-slate-700 text-sm">{a}</div>
  </div>
);

const ContactPage: React.FC = () => {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [msg, setMsg] = useState("");
  const [ok, setOk] = useState<string | null>(null);
  function submit(e: React.FormEvent) {
    e.preventDefault();
    // DEMO: console; PROD: POST to /api/contact
    console.log({ name, email, msg });
    setOk("Thanks! We received your message.");
    setName(""); setEmail(""); setMsg("");
  }
  return (
    <form onSubmit={submit} className="max-w-xl rounded-3xl border bg-white p-6 shadow-sm grid gap-3">
      <h2 className="text-2xl font-black flex items-center gap-2"><Mail className="w-5 h-5 text-emerald-700"/> Contact</h2>
      <input value={name} onChange={e=>setName(e.target.value)} placeholder="Name" className="px-3 py-2 rounded-xl border" required />
      <input value={email} onChange={e=>setEmail(e.target.value)} type="email" placeholder="Email" className="px-3 py-2 rounded-xl border" required />
      <textarea value={msg} onChange={e=>setMsg(e.target.value)} placeholder="Message" className="px-3 py-2 rounded-xl border min-h-[120px]" required />
      <button className="px-4 py-2 rounded-xl bg-emerald-600 text-white font-semibold">Send</button>
      {ok && <div className="text-emerald-700 text-sm">{ok}</div>}
    </form>
  );
};

// ---------- App ----------

export default function App() {
  const { route, setRoute } = useRoute();
  const [articles, setArticles] = useState<Article[]>(seedArticles);
  const [lastFetched, setLastFetched] = useState<string | undefined>(new Date().toISOString());
  const [playing, setPlaying] = useState(false);

  async function refreshArticles() {
    const data = await fetchArticles(); setArticles(data); setLastFetched(new Date().toISOString());
  }

  return (
    <RouteContext.Provider value={{ route, setRoute }}>
      <Container>
        <AnimatePresence mode="wait">
          <motion.div key={route+String(playing)} initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0, y: -8 }} className="min-h-[50vh]">
            {route === "home" && !playing && <HomePage onPlay={()=>setPlaying(true)} articles={articles} />}
            {route === "home" && playing && (
              <div className="space-y-4">
                <div className="flex items-center gap-3">
                  <button onClick={()=>setPlaying(false)} className="px-3 py-2 rounded-xl border">← Back</button>
                  <h2 className="text-xl font-black flex items-center gap-2"><Gamepad2 className="w-5 h-5 text-emerald-700"/> Eco-Survivor</h2>
                </div>
                <PhaserGame />
              </div>
            )}
            {route === "about" && <AboutPage />}
            {route === "articles" && <ArticlesPage articles={articles} onRefresh={refreshArticles} lastFetched={lastFetched} />}
            {route === "faq" && <FAQPage />}
            {route === "contact" && <ContactPage />}
          </motion.div>
        </AnimatePresence>
        <ChatbotWidget />
      </Container>
    </RouteContext.Provider>
  );
}

/*
=============================================
Deployment & Integration Checklist (Read me)
=============================================

1) Tailwind setup (if not using a build tool):
   <script src="https://cdn.tailwindcss.com"></script>

2) Add dependencies (if bundling):
   npm i react react-dom framer-motion phaser lucide-react

3) Chatbot backend (optional, for real LLM):
   - Create /api/chat endpoint (serverless or Express) that forwards messages
     to your LLM provider (e.g., OpenAI). Return { reply: string }.

4) Articles auto-update:
   - Create /api/feeds serverless function that aggregates RSS/JSON from approved
     sources, normalizes to the Article type, truncates summary to 100–150 chars,
     and caches results. Use a cron (e.g., GitHub Actions, Vercel Cron) at 24h.

5) Hosting:
   - Any static host works for the front-end; serverless for /api/* if used.

6) Game assets:
   - All visuals here are procedurally generated (original). You can later
     replace them with custom SVG/PNG while keeping behaviours the same.
*/

