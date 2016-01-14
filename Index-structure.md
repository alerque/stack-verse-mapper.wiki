The index is a JSON file with the following entries:

	{
		posts: [],
		titles: {}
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

## Verse references and title indexes

Each unique Bible verse reference in a post will have an entry in the `ref` array, with the following structure:

    {
      "osis": "1Sam.19.1-1Sam.19.24",
      "book": "1Sam",
      "start": 495,
      "end": 518,
      "count": 1
    }

The `osis` entry is a normalised verse reference in the OSIS format. The `book` entry gives quick access to the book. The `start` entry is the verse number in that book. So for example, Genesis 2:1 is verse number 32 because Genesis 1 has 31 verses. If a reference covers a range of verses, the `end` entry will give the verse number of the last verse in the range. The `count` entry gives the number of occurrences of this exact verse reference in the post, including the title for questions.

The `title` array of a post marks which of the `refs` entries occur in the title, by listing their index numbers, starting with 0.

# Titles

For each question in the index, the title will be stored in this object, with the key being the question's `id`.