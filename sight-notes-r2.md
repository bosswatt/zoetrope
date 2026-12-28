# Sight

One of three explorations: sight, sound, and movement. This one is about pictures. Read a picture, redraw it as geometry, then make the geometry move.

The tools: APEX, CALICO, ZOETROPE, REEL, YARN and ROSTRUM, with BASTION, ORRERY, DASH LAB, MESA 01, the fractals and LOAD PROBE alongside, all drawn to the FIELDSCREEN standard. Each is one HTML file with no dependencies.

**Anything in quotation marks is Scott Leonard's own wording**, lifted from the chats the revs were built in, with its date and its typos. Everything outside quotes is summary.

## How they were made

Every rev started as a brief from Scott, typed or dictated by voice. Claude (Anthropic) wrote the code. Scott tested each rev on real hardware, usually a budget Moto G phone, and called the verdict. Where a brief left the choice open, these notes say "left to Claude". Each rev gets a new file name, always.

Scott Leonard credits Claude, Anthropic AI model, as the author of this work.

## The ideas at work in sight

The same handful of ideas runs through all three explorations. Here is how each one shows up in the picture tools.

- **Build with the model, run without it.** Every tool here is a fixed procedure. The same picture gives the same SVG every time. A finished scene is a page that plays by itself, and ZOETROPE's output has no script in it at all.
- **Keep making and judging apart.** APEX runs two engines against each other and lets a referee grade the results against the source. The model wrote both engines and the referee, and after that none of them needs the model.
- **Help the model see.** YARN's text reader exists so a model can take a drawing apart, not to set pretty type. Its links and its Mermaid export are the same move: the picture comes out as something a model can read.
- **An address is not a meaning.** A grid over a picture says where, not what. ROSTRUM r7 used that on purpose: "instead of... telling what the characters are doing, I'm just going to tell you where they are". The person supplies the meaning, the grid supplies the address, and the effort goes into composition.
- **A format both can read.** ROSTRUM's sheet is a few plain lines that describe a whole take. A person can type it, a model can write it, and every saved scene carries its own sheet inside.
- **A style of its own.** Tracing was never meant to compete with the picture it starts from: "its art through imitation not competition". What comes out is "its own art style born out of our coding style". It takes two engines to get there: "you really do need like two adjacent but totally separate art styles to kind of pull off the trick we're doing".
- **Activity over fidelity.** "it really kicks butt when you show the most details for the least amount of time". "two little pixels sell the whole scene".
- **The cheapest phone is the bar.** ZOETROPE ran for a week on a Moto G before it was called done. A sixty-second scene fits in 1.46 MB.
- **Ask the user, even when the user is the model.** His question about ROSTRUM: how would the tool change "if it was just purely going to be used by... you specifically"?

---

## APEX (summer 2026)

A raster-to-SVG vectorizer that runs two engines against each other and referees the result.

- **SQUINT** cuts the picture into rectangles and guarantees coverage. **LINEFINDER** segments it by colour. **MASCARA** lifts crisp shapes out and redraws them on top. A referee grades every candidate against the source and picks the simplest one that is close to the best.
- **BARNCAT** reads text in two tempers: the cautious "barn cat" and the aggressive "alley cat".
- R5 added a more detailed cut as a second option. After testing on device: "a very successful rev".
- R5.1: he asked for a module that finds eyes and other small circles and puts them back, because "two little pixels sell the whole scene".
- **Apex-Cheshire r1** split off for the text reader. He gave it the Cheshire Cat's "which way I ought to go" exchange from Alice as its epigraph.

## CALICO (Dec 26 2026)

CALICO was a working name given in chat. A fork of Apex-Cheshire for illustrations, not diagrams.

- His question: what would it take to run the engines at 2× or 4× without losing their style.
- r1 verdict: "looking really good", "works great on everything".
- His direction: he sees LINEFINDER and the home-made engines as two lineages and wants this tool leaning on the home-made ones. LINEFINDER is "almost too good". He is happy for the result to be "a very detailed mosaic kind of thing".
- r2 added an 8× button and a way to limit the run to one lineage. "I really like the views that you get out of it". "8x is close on Squint, because I think it produces a style that almost like stacks on top of the pixel art".

## ZOETROPE (Sept to Oct 2026)

A GIF goes in and one animated SVG comes out, with no JavaScript in the output.

- The concept, Sept 2026: "the wildest image file format exchange tool", built as "a concise demo of our skills". The name is his.
- r1 verdict after a week on his phone: "a masterpiece", "totally a hit". The only gap was a crop.
- r2, "the final cut": crop, longer clips, bigger files.
- r3, "an experimental r3": GIF in, GIF out, every frame redrawn in ASCII. He called ZOETROPE "a one of a kind tool and some of our most interesting work".

## REEL (Sept 2026)

A GIF tool in three steps: r1 turns an animated SVG into a GIF, r2 composes several GIFs on one stage, r3 merges both into a small "gif video editor" with clips dragged onto scenes.

## YARN (Oct to Dec 2026)

A picture goes in and a one-to-one SVG comes out. YARN was a working name given in chat.

- **The back story.** An earlier attempt at tracing network diagrams found lines and blocks without trouble, but text beat it and work stopped. Once the text reader existed he came back: the problem had been "75% OCR engine".
- **The ask** (Oct 13 2026): build "line finder v2", so that any picture with a coherent diagram on it becomes an SVG that can be animated.
- r1 was built on one text reader. He deleted the thread and restarted on another, the one that "simply doesn't miss".
- r2 rules: assume only blocks, connectors and text. Output must be one-for-one.
- r3 tuning from his own diagrams: be more conservative about what counts as a link, and carry arrows and text over exactly as drawn. After r3: "when connection is made it's valid".
- r4, against eight sample diagrams: "all issues totally resolved".
- r5 was a free rev. It added links, an ID overlay and Mermaid export, which he called "super clutch".
- **r6** (Dec 17 2026): he ran it on full illustrations instead of diagrams. The result was "its own art style born out of our coding style". His plan for it: story panels that are really SVG geometry, so that "a select few will realize the whole thing is defined as SVGs".
- **r7** (Dec 18 2026): "imagine if we could focus the program on finding not blocks per say but just blobs". Click a thing in the picture, the tool lifts it out, fills the hole, and gives back a copy that can be moved.

## ROSTRUM (Dec 18 to 27 2026)

The name is his. A camera and animation bench on top of YARN that turns one still picture into a short moving scene.

### r1 to r7: the bench

- **r1.** His brief, as typed:

  "Rostrum R1 - gonna leave this super opened ended as I think you already get it but - tool uses yarn as base to select something to animate just based on shared color.  A few options are presented or cycled through.  Zoom - typically starts zoomed in impossibly far and slowly zooms outward, only showing the entire scene just as the dialog ends.  Monolog  - clicking/tapping an area quickly zooms in there, then back out. Dialog button - a click hold and drag operation or touch and drag between two points zooms into one, then from there moves to the other, then zooms back out."

  From Claude's note on delivery: "`rostrum-r1.html` is ready: drop a panel in and it arrives as the ZOOM, with one colour already moving." One call left to Claude: "The line is the clock." A shot lasts as long as its words take.

  Verdict: "This is totally cool!" Motion applied to skin tones "provide head nodding, breathing, and a very subtle limb movement". "characters could breath faster or slower or....stop. A focused character wouldn't do much moving at all". "The camera stuff is good enough too - shows the range".

- His general idea of the zoom: "start with a single pixel filling the screen, or filling most of it, then it just zooms".
- **r2.** "We have all the base functions....just need a syntax to document them for a copy out load in thing". That syntax is the sheet, a few plain lines that describe a whole take. "Nice work!"
- **r3.** Dialogue boxes: "Ideal would be this click and drag box where you want the dialog element to actually display - how to blend with background is chef's choice". "totally cool!"
- Then he asked whether the model could fill in a whole scene from the picture alone: "OK the images are easy to get - I wonder if from this stage you could fill in a typical scene on your own?" On the result: "My friend that is amazing! I dont think ive seen anything like it!"
- **r4.** Small pictures get doubled before tracing. "definitely take a break and let's update the tool to R4. That's what we need". "Totally cool".
- **r5.** Takes strung into one reel. "It's good, it's good".
- **r6.** Every frame goes through the tracer, with no untraced pictures mixed in: "It's kind of jarring like when it goes between the formats". On the result: "Good. Nobody wants to see that GPT stuff anyway. But when you put it through Yarn, it becomes not even ours, but the stories".
- **r7.** A lettered grid over the picture. His method from there: "instead of... telling what the characters are doing, I'm just going to tell you where they are", because "tons of tokens are being burned... to a problem we've already solved". On the first scene cut that way: "It's perfect. Like, Yarn carries it all the way through. It's just its own style, and that's all there is to it". On the pace: "that was a minute long, and it took me a minute to prompt you... how long do you want this book to be?"
- Timing he settled on: "it really kicks butt when you show the most details for the least amount of time. And I know that's counterintuitive". "45 seconds to a minute, I think, is the ideal length for these". "10 seconds per like any zoom point, I think, is the winner".
- A question he put to the model (Dec 20 2026): how would the tool change "if it was just purely going to be used by... you specifically"?

### r20 to r27: pages, not files

- **r20** (Dec 22 to 23 2026). The output became a standalone HTML page per scene, stepped through with the keyboard. He cited Tom Goes to the Mayor as a closer fit for the deadpan tone than Ken Burns. Verdict after a day: "nice work! been testing throughout the day, no issues and have a clear path for r21".
- **r21.** Aspect ratio. He kept full-screen wide shots: "I have some sympathy for that guy who insisted all his movies be shot in imax you lose something in the compromise that outweighs the cost of mobile users having to turn their phones sideways". Zoomed shots are squares. A monolog sits beside its square and is the only beat that waits for a tap. "looking good!"
- **r22.** "all scenes default to soft with flow on - the animated paths are fairly rare in the background but add something unique to the whole thing we should keep". Plus a button to change the colour animation of a whole scene.
- **r24, MATH.** "Came out of cyclotomic left field": his idea of using cyclotomic fields for exact symmetries and lattices in the SVG, added as a trace option. What it does was worked out by Claude.
- **r25, r26.** Three strengths of it, "math, super math, and the most aggressive perhaps costly 'space math'", with the strongest on by default for wide shots and off for squares. Verdict: "been testing it all day dude this is my xmas gift its totally sweet - that last idea takes it into a space of its own and it's simply cool AF". "we're getting close to something that can roll a book".
- **r27.** A template for diagram scenes beside the traced ones. "I could never make that in a custom tool". "for me to make scene and you to make diagram is about 5 minutes for a 1 min section - pretty dam ok". "results are breathtaking! To see something in my head come alive in our style is pretty cool".

### r30 to r419: the final look

- **r30 to r413** (Dec 25 to 26 2026) settled the look. A picture is cast in 13 or 31 colours, "that way some scenes can still carry weight and other can be more comic book style sketches". The wide shot is drawn coarse and each square is traced again in finer detail.
- What he was protecting: "when you do the square zoom on certain areas, they become more like resolute or easy to see. That was a heavy lift and it's paid off well". "like you really are like zooming in on it as if you were there. It's a kind of technique I've never seen before, and I think that's really only possible with SVGs".
- On r41: "I really like the way it kind of resolves the scenes now. It's way faster too, so that was a strong rev. Good reduction".
- On the look: "It's meant to be kind of a mosaic. It's artistic choice more or less that works in with the other parts of it". And: "a newer form of art - not the first, but we stand in a room among few".
- **r414.** His read of what made the line work: "you really do need like two adjacent but totally separate art styles to kind of pull off the trick we're doing". So wide shots are drawn by CALICO's SQUINT in 31 colours and squares by YARN in 13: "So it goes from fever dream to space pulp". Verdict: "Dude its looking good!", "16x seems like interesting ballance". On weight: "packing a low res but still enjoyable ~60 sec scene into 1.46 MB is beast mode". "its art through imitation not competition".
- **r415.** Tapping an earlier square adds the next line to it. And flash scenes: "ability to show a specific scene for less than 1 sec - perhaps a half second or 0.43 seconds if we must". Verdict: "Looking good to me", "No issues. That was exactly the effect".
- **r416.** Pages chain into a story. A page saves under a scene word and a number, "like museum 01", and knows what comes next. "let's just keep it simple". Once named, the names are "sacred".
- **r417.** A small player fix made by Claude, not asked for. His to keep or drop.
- **r419** (Dec 27 2026). A second tool beside r417. It makes small films on the game's own frame from PIRANESI scripts, where r417 starts from a picture. His brief: "blend our previous work with the game and the modeling scripts", with the same page chain as r416, "essentially films". "It's not going to be a template, but something the user uses". The four ways to stage a scene were left to Claude.
- Where he wants it to go: "The integration of the game, I think, is going to be our like final stroke of genius".

## BASTION (Sept to Nov 2026)

An isometric block diagram tool. Blocks are joined by animated paths that find their own route, and the result exports as a GIF.

- v4's step zoom became his reference for how zoom should be done: "a perfect implement imo".
- v5 took its animations from ORRERY. "I really like it!" The new colour scheme was "actually the biggest win imo": "the color is better served to details".
- v6: a much larger grid and a small persistent menu.
- Where he wants it to go: blocks that are stacks, not single connectors. A network switch talking to other gear on one layer, with its power supply visible on the layers beneath. "I think we're close to it".
- A rule he set here: no "token bonfires". A loose question about code gets an answer about the code, not an unrequested rewrite with a test suite attached.

## ORRERY (Oct 2026)

An experimental radial menu meant as a standard for the other tools.

- r4: one ring, holding only kinds of animation (shake, pulse, blink), never settings like colour or speed.
- r5: three rings that open like petals: family, then kind, then colour.
- r6: a gallery of what the menu itself can do, from very simple to very complex, to see what a cheap phone can carry.
- He likes the path animations best: "where it shines".

## DASH LAB (Nov 20 2026)

A small bench for dash patterns on lines.

- "CHIRP is totally cool!" He found "something really special" in that one pattern: it "jumps out of the page" in a way the others do not. He called it an accidental discovery.
- His follow-up: two of them as the edges of a road that keeps twisting, so it looks like driving.

## MESA 01 (July 2026)

A picture goes in, gets cut into cells, and each cell is pushed up into a block. Brightness sets the height. The cut tree already holds the drawing order from back to front, so nothing has to be sorted.

## Fractals with no libraries (Nov to Dec 2026)

Raymarched WebGL scenes in one file.

- r2: "absolutely remarkable". One scene, X-RAY, he kept for later as "the coolest loading screen I think you could ever possibly make".
- The ball, which read to him like the Red Queen: "a beauty type thing", not a psychedelic one. r3: "I love it. This is outstanding".
- The bar for every version: "if we pass it on this phone, we're good, period".
- His later judgement: "the ball is a flex but the tree is true masterpiece".

## LOAD PROBE (Sept 2026)

Measures what a device can draw by adding particles until the frame time settles. v2 got about three times as far as v1 on the same old Android phone.

## FIELDSCREEN

The standard the tools are drawn to: a light background (#F5F5F0) that reads outdoors, system fonts, touch targets big enough for a thumb, no dependencies, and animation only where it carries information.

---

## The other explorations

- **Sound**: songs from numbers. Funkinfinity and the tools around it.
- **Movement**: how a person and a model work together. HUELLA, LINCE and RAIDBOT, plus the ideas all three explorations lean on.
- **The game**: where the three meet.
