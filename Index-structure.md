The index is a JSON file with the following entries:

	{
		posts: [],
		questions: {}
	}

# Posts

Each post object has the following structure:

    {
      "id": 10,
      "type": "q",
      "parent": 5,
      "title": [],
      "refs": []
    }

The `id` entry is the post ID. The `type` entry indicates whether a post is a question or answer. The `title` entry is only present for questions, and `parent` entry is only present for answers.

## Verse references and title indices

Each unique Bible verse reference in a post will have an entry in the `ref` array, with the following structure:

    {
      "osis": "1Sam.19.1-1Sam.19.24",
      "book": "1Sam",
      "start": 495,
      "end": 518,
      "count": 1
    }

The `osis` entry is a normalised verse reference in the OSIS format, normalised according to the ESV versification scheme. The `book` entry gives quick access to the book. The `start` entry is the verse number in that book. So for example, Genesis 2:1 is verse number 32 because Genesis 1 has 31 verses. If a reference covers a range of verses, the `end` entry will give the verse number of the last verse in the range. The `count` entry gives the number of occurrences of this exact verse reference in the post, including the title for questions.

The `title` array of a post marks which of the `refs` entries occur in the title, by listing their index numbers, starting with 0.

# Questions

For each question in the index, an entry will be stored in the `questions` object, with the key being the question's `id`. Each entry has this structure:

	{
		"title": "Num. 15:36 in light of Deu. 31:28 & 31:30 - \"All the congregation of Israel\"",
		"tags": [ "Deut", "Num" ],
		"general_tag": 1
	}

The `title` is of course the Question's title. The `tags` array gives a list of OSIS book values for books that were found in the question's tag list. The less Bible focused sites like History don't use tags for each book of the bible, so `general_tag` will be set to `1` if a general tag like "bible", "christianity" or "judaism" is found. These general tags are defined in [config.json](https://github.com/alerque/stack-verse-mapper/blob/master/config.json). If no appropriate tags are found then neither `tags` nor `general_tag` will be present.