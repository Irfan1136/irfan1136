import os, random
random.seed(7)
F = {'M':"17 27 21 21 17 17 17", 'O':"14 17 17 17 17 17 14", 'H':"17 17 17 31 17 17 17",
     'A':"14 17 17 31 17 17 17", 'E':"31 16 16 30 16 16 31", 'D':"30 17 17 17 17 17 30",
     'I':"31 4 4 4 4 4 31", 'R':"30 17 17 30 20 18 17", 'F':"31 16 16 30 16 16 16",
     'N':"17 25 25 21 19 19 17"}

on, x = set(), 2
for ch in "MOHAMED IRFAN M":
    if ch == ' ':
        x += 3
        continue
    for r, n in enumerate(F[ch].split()):
        on |= {(x+c, r+2) for c in range(5) if int(n) >> (4-c) & 1}
    x += 6

W, H, P = x+1, 11, 12
w, h = W*P+16, H*P+16

def box(c, r):
    return f'x="{c*P+8}" y="{r*P+8}" width="10" height="10" rx="3"'

css = """
.d{animation:drop 8s cubic-bezier(.3,1.5,.5,1) infinite both}
@keyframes drop{0%{opacity:0;transform:translateY(-70px);fill:#fff}
12%{opacity:1;transform:translateY(0);fill:#ffb3bd}
20%,84%{opacity:1;transform:translateY(0);fill:#e11d48}
94%,100%{opacity:0;transform:translateY(50px);fill:#7f1d1d}}
.t{animation:twinkle 3s ease-in-out infinite}
@keyframes twinkle{0%,100%{fill:#161b22}50%{fill:#9f1239}}
.s{animation:shine 8s linear infinite}
@keyframes shine{0%,35%{transform:translateX(-120px)}65%,100%{transform:translateX(END)}}
""".replace("END", f"{w+120}px")

s = [f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {w} {h}" width="{w}">',
     f'<style>{css}</style>',
     '<defs><linearGradient id="g"><stop offset="0" stop-color="#fff" stop-opacity="0"/>'
     '<stop offset=".5" stop-color="#fff" stop-opacity=".95"/>'
     '<stop offset="1" stop-color="#fff" stop-opacity="0"/></linearGradient><clipPath id="c">',
     ''.join(f'<rect {box(c, r)}/>' for c, r in sorted(on)),
     '</clipPath></defs><rect width="100%" height="100%" rx="14" fill="#0d1117"/>']

for c in range(W):
    for r in range(H):
        extra = ''
        if random.random() < .07:
            extra = f' class="t" style="animation-delay:-{random.random()*3:.2f}s"'
        s.append(f'<rect {box(c, r)} fill="#161b22"{extra}/>')

for c, r in sorted(on):
    delay = c*.018 + random.random()*.35
    s.append(f'<rect {box(c, r)} class="d" fill="#e11d48" style="animation-delay:{delay:.2f}s"/>')

s.append(f'<g clip-path="url(#c)"><rect class="s" width="90" height="{h}" fill="url(#g)"/></g></svg>')

os.makedirs('assets', exist_ok=True)
open('assets/name.svg', 'w').write(''.join(s))
