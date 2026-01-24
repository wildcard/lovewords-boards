# Contributing to LoveWords Community Boards

Thank you for considering contributing a communication board! Your contribution helps make AAC more accessible for everyone.

---

## 🎯 What We're Looking For

We welcome boards that:
- ✅ Fill a specific communication need
- ✅ Use clear, accessible language
- ✅ Follow quality guidelines
- ✅ Are appropriately licensed for community use

**Examples:**
- Specialized vocabulary (medical, educational, workplace)
- Cultural/language adaptations
- Topic-specific boards (hobbies, activities, interests)
- Accessibility-optimized boards (switch scanning, eye gaze, large buttons)

---

## 🚀 How to Submit

### Option 1: Pull Request (Recommended)

1. **Fork this repository**
2. **Create your board directory**
   ```bash
   mkdir boards/your-board-name
   ```
3. **Add your files**
   - `your-board-name.obf` (required)
   - `thumbnail.png` (optional, 256×256px)
4. **Add to catalog.json**
   ```json
   {
     "id": "your-board-name",
     "name": "Display Name",
     "description": "Clear description",
     "category": "emotions|daily-life|social|accessibility",
     "author": "Your Name",
     "tags": ["tag1", "tag2", "tag3"],
     "grid": {"rows": 4, "columns": 4},
     "buttons": 16,
     "url": "https://raw.githubusercontent.com/.../your-board-name.obf"
   }
   ```
5. **Create pull request**

### Option 2: Issue Submission

1. [Open an issue](https://github.com/wildcard/lovewords-boards/issues/new?template=board-submission.md)
2. Attach your `.obf` file
3. Fill out the board metadata template
4. We'll add it to the catalog for you!

---

## ✅ Quality Guidelines

### Board Design

**DO:**
- ✅ Use clear, simple language
- ✅ Choose high-contrast colors
- ✅ Test with real users when possible
- ✅ Group related concepts logically

**DON'T:**
- ❌ Use offensive or inappropriate content
- ❌ Include personal/private information
- ❌ Create duplicate boards (search first!)
- ❌ Use copyrighted images without permission

### Metadata

- **Board ID:** lowercase, hyphen-separated (e.g., `morning-routine`)
- **Board Name:** Title case (e.g., "Morning Routine")
- **Description:** One clear sentence about purpose
- **Tags:** 3-5 relevant lowercase keywords
- **Category:** Choose most appropriate category

---

## 📝 OBF File Validation

Your `.obf` file must:
- ✅ Be valid JSON
- ✅ Follow [Open Board Format specification](https://www.openboardformat.org/)
- ✅ Have `format: "open-board-0.1"`
- ✅ Include required fields: `id`, `name`, `buttons`, `grid`
- ✅ Have matching grid dimensions and button order

**Tip:** If your board imports successfully in LoveWords, it's valid!

---

## 🏷️ Licensing

By submitting a board, you agree to license it under [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/) unless you specify otherwise.

**Why CC0?**
- Ensures boards are freely usable by everyone
- No attribution required
- Maximum accessibility and reusability

---

## 🔍 Review Process

All submissions go through review:
1. Automated validation (JSON format, OBF spec)
2. Human review (content, quality, accessibility)
3. Feedback if needed
4. Approval & merge

**Review timeline:** Usually 2-7 days

---

## ❓ FAQ

**Q: Can I submit a board in another language?**
A: Yes! Set the `locale` field in your `.obf` file.

**Q: Can I update my board after submitting?**
A: Yes! Submit a PR with your updated `.obf` file.

**Q: What if my board is similar to an existing one?**
A: That's okay if it serves a different purpose or audience.

---

**Thank you for helping make communication accessible to everyone!** ❤️
