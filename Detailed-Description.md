+ [TxtDictionary](#txtdictionary)
+ [TxtWord](#txtword)
+ [SyllableList](#syllablelist)

## TxtDictionary

Bir alana özgü veya Türkçe sözlüğü yüklemek için kullanılır. Ayrıca yanlış yazılmış
kelimeler ve yanlış yazılmış kelimelerin doğru formları da yüklenebilir.

Türkçe sözlüğü ve yazım yanlışları sözlüğünü yüklemek için

	a = TxtDictionary()
	
Alana özgü sözlüğü ve yazım yanlışı sözlüğünü yüklemek için

	TxtDictionary(self, fileName=None, misspelledFileName=None)

Belirli bir sözcüğün sözlükte olup olmadığı,

	getWord(self, name: str) -> Word

## TxtWord

Sözlükteki kelimelerin özellikleri TxtWord sınıfının, isim olup olmadıkları

	isNominal(self) -> bool

sıfat olup olmadıkları,

	isAdjective(self) -> bool

bileşik isim olup olmadıkları

	isPortmanteau(self) -> bool

ünlü uyumuna uyup uymadıkları

	notObeysVowelHarmonyDuringAgglutination(self) -> bool

ek aldıklarında yumuşayıp yumuşamadıkları

	rootSoftenDuringSuffixation(self) -> bool

## SyllableList

Kelimeyi hecelerine ayırmak için de SyllableList sınıfı kullanılır.

	SyllableList(self, word: str)
