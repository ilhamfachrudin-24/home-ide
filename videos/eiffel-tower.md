# The con man who sold the Eiffel Tower

A one-minute story about a swindler who sells 7,000 tons of tower to a scrap dealer, and why nobody calls the police.

**[Watch it on YouTube](https://www.youtube.com/shorts/88zVROp8q9I)** (1:05, in Indonesian)

<p>
  <img src="../assets/eiffel-hotel.webp" width="32%" alt="The con man shows a drawing of the tower to scrap dealers in a hotel room" />
  <img src="../assets/eiffel-whisper.webp" width="32%" alt="One dealer whispers to another under the tower" />
  <img src="../assets/eiffel-carriage.webp" width="32%" alt="The con man drives a horse carriage with a dealer behind him" />
</p>

## How it was made

| Step | What happened | Tool |
| --- | --- | --- |
| Idea | My own, developed in conversation with AI | Claude |
| Script | Written by AI from that idea | Claude |
| Reference images and shots 1 to 5 | Generated | Canva AI |
| The other 7 shots | Generated | GPT Image 2.6, through vidIQ |
| Movement | Slow zooms and pans over still pictures | ffmpeg |
| Voice | "Rendi, Natural Indonesian Narrator", played at 1.4 times the speed | ElevenLabs v4 |

## What to look for

**The characters stay the same.** Twelve pictures came from two different image tools, and the people still look alike. The next section shows how.

**Nothing is animated.** The characters are still pictures. The camera moves instead, and a fast voice and large captions carry the pace.

**The end returns to the start.** The dealer who laughs loudest in the first scene sits in the front row in the last one.

## How the prompts work

The plan had 16 shots. The final video uses 12 pictures. Every prompt is built from the same four parts:

1. **One style sheet**, repeated word for word: flat cartoon characters on a detailed 3D background, warm light, low camera.
2. **One fixed description for each person**, with one colour each. Purple is the con man, mustard yellow is Poisson, red is the fat dealer. A viewer can tell them apart in a second.
3. **The place and the camera.**
4. **One clear action.**

A reference picture with the three main characters came first, and was attached to every shot.

### One example: shot 8, the whisper

<img src="../assets/eiffel-whisper.webp" width="32%" alt="The finished picture of shot 8, with a caption added later" />

The parts that are new in this shot, after the style sheet and the character descriptions:

```text
Setting and camera: Tight two-shot under the tower's iron legs, the carriage
blurred in the background.

Action: Poisson narrows his eyes and looks suspiciously towards the camera.
The fat dealer leans down to Poisson's ear, cups a hand around his mouth and
points with his thumb back at the shabby horse carriage behind them, which has
a cracked wheel.
```

The other prompts are not public. I am happy to walk through them in an interview.

## Script

### Indonesian, as spoken

> Seorang penipu mengundang 6 pedagang besi tua ke rapat rahasia di hotel mewah Paris. Dia menyamar sebagai pejabat negara, dan keenam pedagang itu berebut satu hadiah: 7.000 ton besi Menara Eiffel.
>
> Di depan mereka, dia membuka map bertuliskan 7.000 dan bilang menara itu terlalu mahal dirawat. Seorang pedagang gendut tertawa paling keras: "Menara dijual? Sekalian saja kau jual Sungai Seine!" Penipu itu hanya tersenyum, menyuruh semua orang bersumpah diam, dan menolak menjelaskan apa pun.
>
> Lalu, dia mengajak mereka naik kereta kuda untuk melihat menara itu dari dekat. Pedagang bernama Poisson menatap baut-baut berkarat dan mulai menghitung uangnya sendiri. Tapi Poisson curiga, dan pedagang gendut berbisik, "Pejabat sungguhan tidak naik kereta sewaan."
>
> Penipu itu lalu meminta amplop tebal berisi uang suap, dengan wajah malu-malu. Poisson langsung lega, karena menurutnya hanya pejabat asli yang berani minta suap. Dia membayar dua kali.
>
> Esok paginya, kamar hotel itu kosong, dan penipu itu sudah naik kereta ke Wina. Poisson berdiri sendirian di bawah menara, memegang kuitansi senilai 7.000 ton besi.
>
> Kau tahu, korban penipuan yang malu jarang melapor, karena melapor berarti mengakui dirinya bodoh. Jadi, tidak ada polisi yang mencarinya, dan sebulan kemudian penipu itu kembali ke Paris. Dia mengundang 6 pedagang baru, dan pedagang gendut yang tertawa itu duduk di kursi paling depan.

### English translation

> A con man invites six scrap dealers to a secret meeting in a luxury hotel in Paris. He poses as a government official, and the six compete for one prize: the 7,000 tons of iron in the Eiffel Tower.
>
> In front of them he opens a folder marked 7,000 and says the tower costs too much to maintain. One fat dealer laughs the loudest: "The tower is for sale? Then sell us the Seine as well!" The con man only smiles, makes everyone swear to keep quiet, and refuses to explain anything.
>
> Then he takes them by horse carriage to see the tower up close. A dealer named Poisson looks at the rusty bolts and starts counting his money. But Poisson is suspicious, and the fat dealer whispers, "A real official doesn't ride in a rented carriage."
>
> The con man then asks, looking embarrassed, for a thick envelope with a bribe. Poisson is relieved at once: to him, only a real official would dare to ask for one. He pays twice.
>
> The next morning the hotel room is empty, and the con man is on a train to Vienna. Poisson stands alone under the tower, holding a receipt for 7,000 tons of iron.
>
> Victims who feel ashamed rarely report a fraud, because reporting it means admitting they were fooled. So no police look for him, and a month later the con man returns to Paris. He invites six new dealers, and the fat one who laughed sits in the front row.

The story is based on Victor Lustig, who posed as an official and sold the tower for scrap in 1925. This is a dramatised version: scenes and dialogue were written for the video.

---

[Back to all videos](../README.md)
