# TryHackMe - Overheard at Breakfast (OSINT)

- **Room:** [Overheard at Breakfast](https://tryhackme.com/room/hh-overheardatbreakfast-6f01793c)
- **Event:** Hacker Holidays: Day 6
- **Category:** OSINT
- **Difficulty:** Easy

---

## 📋 Scenario
A screenshot of a private Discord conversation was captured at the Byte Lotus Hotel breakfast terrace. The goal is to analyze the conversation, extract identifying clues, and locate a hidden online profile to retrieve the flag.

---

## 🔍 Step-by-Step Walkthrough

### 1. Analyzing the Conversation
In the provided Discord screenshot between **Ponzi** and **Lambo!**, Lambo reveals two key pieces of information:
1. He used a free tool starting with the letter **"G"** to upload his profile and link his other social media accounts → **Gravatar** (*Globally Recognized Avatar*).
2. His email address: `lambobytelotushotel@gmail.com`.

### 2. Generating the MD5 Hash
Gravatar links user profiles to the **MD5 hash** of their lowercase email address. Using a Linux terminal, we generate the MD5 hash without a trailing newline (`-n`):

```bash
echo -n "lambobytelotushotel@gmail.com" | md5sum
```

**Result:**
```text
d4a5fc5d3128890778667e24617d7cc0
```

### 3. Locating the Hidden Profile
We append the MD5 hash to the Gravatar URL:
`https://gravatar.com`

On **Lambo's** profile page, the bio contains a Base64-encoded string:
```text
VEhNe1MzY3JlVF9QcjBmaWxzX0g0c19iMzNuX0lkZW50MWZpM2R9
```

### 4. Decoding the Flag
Back in the terminal, we decode the Base64 string using `base64 -d`:

```bash
echo -n "VEhNe1MzY3JlVF9QcjBmaWxzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
```

**Flag:**
```text
THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}
```

---

## 💡 Key Takeaways
- **OSINT & Gravatar:** Even when users delete their main social media accounts, forgotten Gravatar profiles tied to their email address can still expose usernames, bios, and linked accounts.
- **Linux CLI Piping:** Using `echo -n` with `|` allows quick hashing (`md5sum`) and decoding (`base64 -d`) without creating temporary files.
