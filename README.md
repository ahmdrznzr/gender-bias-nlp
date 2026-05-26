
![19th century literature](images/vintage-books-aligned-in-a-row-showing-worn-covers..jpg)

# Detecting gender bias in literature using NLP techniques

## Introduction

This study investigates the representation of male and female characters in nineteenth-century English literature through Natural Language Processing (NLP) methods. The corpus consists of two novels: *Pride and Prejudice* by Jane Austen and *Jane Eyre* by Charlotte Brontë. The main purpose of the project is not only to identify possible patterns of gender representation, but also to examine how effective computational and quantitative methods are when applied to literary texts.

The project is divided into two main parts. The first part relies on statistical and lexical analysis. It examines word frequencies, gendered pronoun mentions, and the adjectives and verbs that occur near male and female references. This provides a baseline for exploring whether quantitative linguistic patterns can reveal meaningful differences in characterization.

The second part moves beyond surface-level word frequencies by using transformer-based sentence embeddings. In this stage, sentences containing male and female references are represented in a semantic vector space. Dimensionality reduction and clustering are then used to explore whether gendered references tend to appear in different semantic or narrative contexts.

The main research question is:

**How are male and female characters represented in *Pride and Prejudice* and *Jane Eyre*, and to what extent can NLP methods capture these differences?**

The project also addresses the following sub-questions:

1. Are male and female characters mentioned with different frequencies?
2. Are male and female characters described differently?
3. Do male and female characters perform different types of actions?
4. Is there a difference in sentiment associated with male and female mentions?
5. Do these patterns differ between *Pride and Prejudice* and *Jane Eyre*?
6. Can sentence embeddings help identify the semantic and narrative contexts in which male and female characters appear?
7. How reliable and interpretable are clustering methods when applied to literary sentence embeddings?
8. To what extent can gendered social roles or representational patterns be observed in the embedding space?

Finally, the project reflects on the effectiveness and limitations of these methods in the study of classic literature. Rather than treating computational results as definitive interpretations, the analysis considers them as exploratory tools that can reveal patterns while also requiring critical human interpretation. The conclusion discusses how this approach could be improved in future research through richer character annotation, larger corpora, alternative embedding models, and more advanced methods for evaluating semantic clusters.##A study of gender bias in the 19th century English literature

## Methodology

This project uses a mixed computational methodology to investigate gender representation in three nineteenth-century English novels: *Pride and Prejudice*, *Jane Eyre*, and *Great Expectations*. The analysis combines frequency-based lexical methods, sentiment analysis, sentence embeddings, and clustering. The purpose is not to produce a definitive literary interpretation, but to evaluate how far NLP methods can help identify patterns in the representation of male and female characters.

### 1. Corpus Selection

The corpus consists of three canonical nineteenth-century English novels:

- *Pride and Prejudice* by Jane Austen
- *Jane Eyre* by Charlotte Brontë
- *Great Expectations* by Charles Dickens

These texts were selected because they contain rich character systems, strong social and gender dynamics, and substantial narrative material involving both male and female characters. Their shared historical period also makes them suitable for comparison, while their different narrative styles allow the project to observe how computational methods behave across different literary contexts.

### 2. Text Preprocessing

The novels were first cleaned by removing metadata, headers, footers, and other non-literary material. The texts were then processed using an NLP pipeline that included sentence segmentation, tokenization, lemmatization, and part-of-speech tagging.

Because full novels are long texts, the processing was performed in chunks to avoid memory issues and to make the pipeline more efficient. This allowed the analysis to preserve the structure of the corpus while making it computationally manageable.

### 3. Gender Reference Detection

The first stage of gender identification uses a pronoun-based approach. Male references were identified through pronouns such as **he**, **him**, and **his**, while female references were identified through pronouns such as **she**, **her**, and **hers**.

![male vs female pronouns mention](images/mal_vs_female_pronoun.png)

his method was chosen because it is transparent, reproducible, and easy to inspect. However, it is also limited: pronouns do not capture all references to characters, and they do not distinguish between grammatical roles such as subject and object. For example, in a sentence such as “John takes her to the house,” both male and female references appear, but they occupy different syntactic roles. Therefore, this method captures gendered presence in a sentence rather than precise agency.

![sendtence counts by gender mention](images/Sentence_counts_by_gender.png)

As an extension, character names were also considered as a second layer of gender reference detection. This allows explicit character references, such as **Elizabeth**, **Darcy**, **Jane**, **Rochester**, **Pip**, or **Estella**, to be included in the analysis. However, pronoun-based and name-based references are treated as analytically distinct, since pronouns capture local discourse-level reference, while names capture explicit character identity.

### 4. Frequency-Based Lexical Analysis

The first analytical phase examines the adjectives and verbs that occur near male and female references. A context window around each gendered reference was used to extract nearby adjectives and verbs. These extracted words were then counted separately for male- and female-associated contexts.

This provides a baseline for investigating whether certain descriptive or action-oriented words appear more often around male or female references. The analysis includes:

- top male-associated adjectives
- top female-associated adjectives
- top male-associated verbs
- top female-associated verbs

This stage is intentionally simple and exploratory. Its main purpose is to observe whether frequency-based methods can reveal meaningful patterns in literary representation.

### 5. Normalized Frequency Analysis

Raw frequency counts can be misleading because one gender may appear more frequently than the other. To make comparison more balanced, adjective and verb frequencies were normalized by dividing each word count by the total number of extracted words in the corresponding gender category.

The normalized results show which words are most common within male- and female-associated contexts. However, normalization does not necessarily identify which words are distinctive to one gender. It only shows relative frequency within each group.

For this reason, normalized frequency is interpreted as a broad baseline rather than as strong evidence of gendered representation.

### 6. Distinctive Word Analysis

To move beyond simple frequency, the project also calculates distinctive words. These are words that occur proportionally more often near one gender than the other.

For example, a word is considered male-distinctive if it appears relatively more often in male-associated contexts than in female-associated contexts. Similarly, a word is considered female-distinctive if it appears relatively more often in female-associated contexts.

This method is useful because it highlights contrastive patterns that may not appear in the most frequent word lists. However, it also has limitations. Distinctiveness scores can be unstable when words occur only a few times, and some noisy tokens may appear due to imperfect preprocessing. Therefore, these results are interpreted as suggestive indicators requiring qualitative validation.

### 7. Sentiment Analysis

The project also applies sentiment analysis at the sentence level. Sentences containing male or female references are assigned sentiment scores, which are then aggregated by gender and by novel.

The purpose of this step is to examine whether male- and female-associated sentences differ in emotional tone. Positive and negative sentiment scores are used as a rough indicator of affective framing.

However, sentiment analysis is treated cautiously. Sentiment models are usually trained on modern language and may not be well suited to nineteenth-century literary prose. They may also fail to capture irony, narrative voice, indirect emotion, or complex literary tone. Therefore, sentiment analysis is used as an exploratory method rather than as definitive evidence.

### 8. Transformer-Based Sentence Embeddings

The second major phase of the project moves beyond surface-level word frequencies by using transformer-based sentence embeddings. Each sentence containing a male or female reference is converted into a high-dimensional vector representation.

Sentence embeddings allow the analysis to compare broader semantic contexts rather than isolated words. This makes it possible to ask whether male and female references tend to appear in different semantic or narrative environments.

Two types of transformer-based models were considered:

- a sentence-transformer model optimized for semantic similarity
- a standard BERT-based model using mean pooling

This comparison is important because different embedding models produce different representations of textual meaning. The project therefore also investigates how model choice affects the interpretation of literary data.

### 9. Dimensionality Reduction with PCA

Because sentence embeddings are high-dimensional, Principal Component Analysis (PCA) was used to reduce the vectors to two dimensions for visualization.

PCA does not preserve all information from the original embedding space, but it provides a useful exploratory view of the data. The goal is to observe whether male- and female-associated sentences appear to form different regions, overlap substantially, or cluster according to other factors such as novel, discourse type, or narrative function.

The PCA visualization is therefore interpreted as an exploratory tool, not as direct evidence of gender separation.

### 10. Clustering Analysis

K-means clustering was applied to the sentence embeddings to identify recurring semantic groupings. The number of clusters was selected using the elbow method, which examines how within-cluster distance decreases as the number of clusters increases.

The clusters were then inspected in two ways:

1. quantitatively, by examining the proportion of male and female references in each cluster;
2. qualitatively, by reading example sentences from each cluster.

This combination is necessary because clustering is an unsupervised method. The algorithm does not know anything about gender or literary meaning; it only groups sentences based on similarity in embedding space. Therefore, the meaning of each cluster must be interpreted through close reading of representative examples.

### 11. Model Comparison

The project compares the behavior of different embedding models. The sentence-transformer model tends to produce more semantically coherent clusters, while the BERT-based embeddings often produce clusters influenced by surface-level features such as sentence length, dialogue structure, or syntactic form.

This comparison is methodologically important. It shows that computational conclusions are not independent of model choice. Different models can produce different semantic structures, and therefore different interpretations.

### 12. Interpretation and Critical Reflection

The final stage combines the quantitative outputs with qualitative interpretation. The project does not treat computational results as objective truths. Instead, they are interpreted as exploratory signals that can support, challenge, or complicate close reading.

The methodology therefore emphasizes both the potential and the limitations of NLP in literary analysis. The methods can reveal patterns in word use, emotional tone, and semantic context, but they cannot fully capture literary meaning, irony, narrative perspective, character complexity, or historical context.

For this reason, the project treats NLP as a tool for guided exploration rather than as a replacement for humanistic interpretation

## Interpretation of the First Phase: Frequency-Based Adjective and Verb Analysis

The first phase of the analysis examines the adjectives and verbs that occur near male and female references in each novel. This provides a simple quantitative baseline for exploring gender representation. However, the results should be interpreted cautiously, because the method is based on proximity rather than precise syntactic or semantic relations. In other words, a word appearing near a gendered reference does not necessarily mean that it directly describes that character or expresses their action.

### General Observation

Across the three novels, the results show a high degree of overlap between male- and female-associated words. Adjectives such as **little**, **good**, **great**, **last**, **young**, **old**, and **black** appear frequently in both male and female contexts. Similarly, verbs such as **look**, **ask**, **tell**, **speak**, **hear**, **leave**, **sit**, **stand**, and **turn** are common across gender categories.

This suggests that the most frequent words are often general narrative vocabulary rather than strongly gender-specific markers. Therefore, simple frequency counts alone do not provide strong evidence of gendered representation. They are more useful as an initial overview of recurring language patterns.

### *Pride and Prejudice*

In *Pride and Prejudice*, the adjective lists for male and female references are quite similar. Both include words such as **good**, **little**, **great**, **happy**, **young**, **ill**, **dear**, and **able**. This indicates that the descriptive vocabulary surrounding male and female references is largely shared.

The verb lists, however, show some more interesting differences. Female-associated verbs include **feel** with a much higher count than the male list, as well as verbs such as **cry**, **talk**, **persuade**, and **consider**. This may suggest that female references are more often connected to emotional, conversational, and reflective contexts. Male-associated verbs such as **reply**, **believe**, **marry**, **mean**, **suppose**, and **bring** are also social and communicative, but they do not show as strong an emotional tendency as the female-associated list.

A cautious interpretation is that *Pride and Prejudice* does not show a sharp difference in descriptive adjectives, but its verbs suggest that female references may be more frequently linked to feeling, social interaction, and emotional response.

### *Jane Eyre*

In *Jane Eyre*, the adjective lists show somewhat more visible gendered tendencies. Male-associated adjectives include **large**, **certain**, **old**, **high**, **white**, **black**, **strange**, **strong**, and **dead**. These words suggest physical description, intensity, and authority, although many are still general descriptors.

Female-associated adjectives include **long**, **young**, **mad**, **cold**, **pale**, **fine**, **low**, **usual**, and **happy**. Several of these words, especially **mad**, **cold**, and **pale**, point toward bodily condition, vulnerability, or emotional atmosphere. This is more interpretable than the adjective results in *Pride and Prejudice*.

The verb lists again show overlap, especially with **look**, **ask**, **leave**, **speak**, **hear**, and **sit**. However, male-associated contexts include verbs such as **stand**, **rise**, **lift**, **appear**, and **love**, while female-associated contexts include **draw**, **pass**, **cry**, **send**, and **return**. These differences are suggestive, but not strong enough by themselves to support a definitive claim.

Overall, *Jane Eyre* appears to produce more interpretable gendered patterns than *Pride and Prejudice*, especially in the adjective analysis. This may be partly due to the novel’s more intense emotional and bodily descriptions.

### *Great Expectations*

In *Great Expectations*, the male-associated adjectives are dominated by terms such as **little**, **great**, **good**, **right**, **old**, **strong**, **large**, **black**, **blue**, and **bad**. These include many physical or evaluative descriptors. Female-associated adjectives include **white**, **bad**, **old**, **dead**, **beautiful**, **poor**, **bright**, **pretty**, and **new**. Compared with the male list, the female-associated adjectives include more terms related to appearance and vulnerability, such as **beautiful**, **pretty**, **poor**, and **dead**.

The verb lists in *Great Expectations* are especially action-oriented. Male-associated verbs include **look**, **put**, **tell**, **ask**, **turn**, **shake**, **sit**, **bring**, **hold**, **keep**, **stand**, **throw**, **pull**, and **feel**. Female-associated verbs include many overlapping terms, such as **look**, **tell**, **put**, **ask**, **stand**, **leave**, **speak**, **sit**, **shake**, and **turn**. However, **love** is notably prominent in the female-associated list.

A cautious interpretation is that *Great Expectations* presents a particularly physical and action-heavy verbal environment, especially around male references. Female-associated contexts also include action verbs, but the presence of words such as **love**, **beautiful**, **pretty**, and **poor** suggests a stronger relation to emotional and aesthetic framing.

### Methodological Reflection

The first phase demonstrates both the usefulness and the limitations of frequency-based analysis. On one hand, it helps identify recurring words and gives an initial overview of gendered linguistic environments. On the other hand, many of the most frequent words are too general to support strong literary interpretation.

There are also clear signs of preprocessing noise, such as **eld** and **’**, which should be filtered or discussed as limitations. In addition, the method does not distinguish whether a gendered reference is the subject or object of a sentence. For example, a sentence containing both a male and female reference may be counted for both categories, even if only one character is performing the action.

For this reason, the first phase should be presented as a baseline rather than as the main evidence of gender representation. Its main value is that it reveals broad tendencies and motivates the need for more refined methods, such as distinctive-word analysis, syntactic analysis, sentiment analysis, and embedding-based clustering.

### Summary

The frequency-based analysis suggests that male and female references share much of the same general narrative vocabulary. The strongest tentative patterns are:

- Female references are often associated with emotional, relational, or bodily terms such as **feel**, **cry**, **pale**, **mad**, **love**, **beautiful**, and **pretty**.
- Male references are often associated with physical action, social interaction, and evaluative description, including words such as **stand**, **bring**, **strong**, **large**, **reply**, and **marry**.
- The differences are not uniform across novels and are clearer in some texts than others.

Overall, this phase is valuable as an exploratory baseline, but it does not provide sufficient evidence on its own. Its most important contribution is methodological: it shows that simple quantitative methods can reveal some patterns, but that literary gender representation requires more context-sensitive forms of analysis.

## Interpretation of Distinctive Words

The distinctive-word analysis suggests that male and female references are often associated with different kinds of descriptive and action-oriented language across the three novels. However, these results should be interpreted as **exploratory patterns** rather than definitive evidence of gender bias. The method is based on word proximity to gendered references, and therefore it does not always capture precise grammatical, semantic, or narrative relations.

### *Pride and Prejudice*

In *Pride and Prejudice*, male-distinctive adjectives such as **liberal**, **violent**, **disagreeable**, **rich**, **formal**, and **successful** suggest that male references are often connected to social evaluation, status, conduct, and public reputation. By contrast, female-distinctive adjectives such as **uneasy**, **melancholy**, **elegant**, **cheerful**, and **confident** point more toward emotional states, social appearance, and personal disposition.

A similar contrast appears in the verbs. Male-distinctive verbs such as **establish**, **accuse**, **require**, **confirm**, and **disgrace** suggest social action, judgment, and authority. Female-distinctive verbs such as **blush**, **embrace**, **reflect**, **anticipate**, and **colour** are more connected to emotion, bodily response, and internal reflection.

This may indicate that the novel’s gendered representation operates partly through a distinction between **male social agency** and **female emotional or relational experience**.

### *Jane Eyre*

In *Jane Eyre*, the contrast is especially visible in the adjectives. Male-distinctive terms such as **stern**, **firm**, **proud**, **resolute**, and **true** suggest a pattern of male characterization associated with strength, authority, self-command, and moral firmness. Female-distinctive adjectives such as **thin**, **slight**, **ill**, **grateful**, **bent**, and **bare** suggest a stronger association with physical vulnerability, bodily condition, and emotional responsiveness.

The verbs show a related pattern. Male-distinctive verbs such as **pursue**, **urge**, **claim**, **threaten**, and **comprehend** imply action, pressure, possession, and control. Female-distinctive verbs such as **consent**, **embrace**, **dislike**, **wash**, and **finish** appear more connected to response, domestic action, or relational positioning.

This supports a cautious interpretation that male characters are often represented through **agency and force**, whereas female characters are more often represented through **embodied, affective, or responsive contexts**.

### *Great Expectations*

In *Great Expectations*, the male-distinctive verbs are particularly concrete and physical: **wipe**, **smoke**, **rub**, **cut**, **swear**, **bite**, **breathe**, and **eat**. This suggests that male characters are frequently represented through bodily action, labor, habit, and rough physical presence. Male-distinctive adjectives such as **blue**, **cold**, **large**, **black**, **deep**, and **private** also suggest physical description and atmosphere.

Female-distinctive adjectives such as **pretty**, **bridal**, **beautiful**, **graceful**, **mad**, **frightened**, and **ghastly** point toward appearance, marriage, emotional intensity, and vulnerability. Female-distinctive verbs such as **adopt**, **love**, **murmur**, **adore**, **brood**, **sew**, and **withdraw** suggest care, attachment, domestic activity, emotional expression, and withdrawal.

This may indicate that the gendered contrast in *Great Expectations* is less about formal social authority and more about a distinction between **bodily action** and **emotional, domestic, or aesthetic framing**.

## General Interpretation

Overall, the distinctive-word analysis suggests recurring gendered patterns across the corpus. Male references tend to be associated with:

- agency
- authority
- social position
- physical action
- public conduct

Female references are more often associated with:

- emotion
- appearance
- vulnerability
- relational roles
- domestic or embodied experience

However, these patterns are not uniform across all novels. *Pride and Prejudice* emphasizes social evaluation and marriage society, *Jane Eyre* emphasizes authority, emotional pressure, and bodily vulnerability, while *Great Expectations* foregrounds physical action, class, domesticity, and appearance.

## Methodological Limitations

Several results also reveal the limitations of the method. Tokens such as **“_”**, **“eld”**, **“’”**, and possibly **“kep”** indicate preprocessing or lemmatization noise. Some words, such as **third**, **second**, **near**, **upper**, or **about**, are not strongly meaningful for gender interpretation.

In addition, distinctive ratios can be unstable when words occur only a few times. For this reason, the results should not be treated as direct proof of gender bias. Instead, they should be understood as computational indicators that require qualitative checking in the original passages.

## Summary

A reliable conclusion is that the distinctive-word analysis reveals suggestive differences in the linguistic contexts surrounding male and female references. Across the novels, male-associated terms more often relate to agency, authority, social action, and physical presence, while female-associated terms more often relate to emotion, appearance, vulnerability, and relational or domestic contexts.

However, because the method relies on proximity-based extraction and ratio-based distinctiveness, the findings should be interpreted as exploratory rather than definitive. They are most useful when combined with close reading and qualitative validation of the original sentences.

## Interpretation of Normalized Frequencies

The per-book normalized frequency analysis provides a more reliable view than the aggregated version, because it preserves the stylistic and narrative differences between *Pride and Prejudice*, *Jane Eyre*, and *Great Expectations*. Normalization allows the comparison of male- and female-associated contexts within each novel by expressing each adjective or verb as a proportion of all extracted words in that gender category.

However, these results should still be interpreted cautiously. Normalized frequency identifies which words are common within each gendered context, but it does not necessarily show which words are distinctive or exclusive to one gender. Many of the most frequent words are general narrative vocabulary.

### *Pride and Prejudice*

In *Pride and Prejudice*, the normalized adjective lists are highly similar across male and female contexts. Words such as **good**, **little**, **great**, **happy**, **last**, **young**, **able**, **ill**, and **dear** appear in both lists. This suggests that the descriptive language surrounding male and female references is largely shared.

The female-associated adjective **little** has a relatively high normalized score, but this should not be overinterpreted without checking the original contexts, since *little* can function in many ways: physical description, emotional tone, affection, or social diminishment.

The verb lists show a more noticeable difference. Female-associated contexts have **feel** as the most frequent normalized verb, with a higher proportion than any male-associated verb. This suggests that female references in *Pride and Prejudice* are more frequently connected with emotion, perception, or internal states. Male-associated verbs such as **leave**, **speak**, **find**, **hear**, **tell**, **reply**, **believe**, and **marry** are strongly social and communicative, but less clearly emotional.

A cautious interpretation is that *Pride and Prejudice* shows little gender separation in basic descriptive vocabulary, but its verb patterns suggest that female references may be more closely associated with feeling and social response.

### *Jane Eyre*

In *Jane Eyre*, the adjective lists show more visible differentiation. Male-associated adjectives include **large**, **certain**, **old**, **high**, **white**, **black**, **strange**, **strong**, and **dead**. These terms suggest physical description, intensity, authority, and atmosphere.

Female-associated adjectives include **little**, **long**, **young**, **mad**, **cold**, **pale**, **fine**, **low**, **usual**, and **happy**. Several of these, especially **mad**, **cold**, and **pale**, point toward bodily condition, vulnerability, or emotional intensity. This makes the adjective results in *Jane Eyre* more interpretable than those in *Pride and Prejudice*.

The normalized verb lists again show overlap, especially around common verbs such as **look**, **ask**, **leave**, **speak**, **hear**, and **sit**. However, male-associated contexts include **stand**, **rise**, **love**, and **feel**, while female-associated contexts include **draw**, **pass**, **let**, **find**, and **like**. These differences are suggestive, but not strong enough alone to support a definitive gender-based claim.

Overall, *Jane Eyre* appears to produce the clearest normalized adjective patterns, particularly around bodily description and emotional atmosphere.

### *Great Expectations*

In *Great Expectations*, male-associated adjectives include **little**, **great**, **good**, **right**, **old**, **strong**, **large**, **black**, **left**, **blue**, **bad**, and **ready**. These terms suggest a mixture of general evaluation, physical description, and narrative action.

Female-associated adjectives include **little**, **white**, **bad**, **old**, **right**, **dead**, **beautiful**, **poor**, **bright**, **pretty**, and **new**. Compared with the male list, the female-associated adjectives include more terms connected to appearance and vulnerability, especially **beautiful**, **pretty**, **poor**, and **dead**.

The verb lists in *Great Expectations* are highly action-oriented for both genders. Male-associated contexts are dominated by **look**, **put**, **tell**, **ask**, **turn**, **shake**, **sit**, **bring**, **hold**, and **hear**. Female-associated contexts share many of the same verbs, but **look** is even more prominent, and **love** appears as the second most frequent normalized female-associated verb.

This suggests that *Great Expectations* has a strongly physical and action-based verbal environment, but female-associated contexts may be more strongly linked to emotional or relational framing through words such as **love**, as well as appearance-related adjectives such as **beautiful** and **pretty**.

### Cross-Novel Interpretation

Across the three novels, the normalized results show that male and female references share a large amount of common narrative vocabulary. Words such as **little**, **good**, **great**, **look**, **ask**, **tell**, **speak**, and **hear** recur across gender categories and novels. This indicates that the most frequent words around gendered references are often not strongly gender-specific.

At the same time, some tendencies emerge:

- In *Pride and Prejudice*, female-associated verbs are especially connected to **feeling and social response**.
- In *Jane Eyre*, female-associated adjectives more clearly suggest **bodily vulnerability and emotional atmosphere**, while male-associated adjectives suggest **physical presence and firmness**.
- In *Great Expectations*, male-associated verbs suggest **physical action and narrative movement**, while female-associated adjectives and verbs point more toward **appearance, vulnerability, and emotional relation**.

### Methodological Reflection

The normalized analysis is useful because it avoids the misleading effects of raw frequency counts. However, it still has limitations. The most frequent normalized words are often broad and general, and many are not meaningful enough to support strong literary claims by themselves.

For this reason, normalized frequency should be treated as a baseline method. It shows which words are common within male- and female-associated contexts, but it should be combined with distinctive-word analysis, sentence-level inspection, and embedding-based methods to produce stronger interpretations.

A reliable conclusion is that normalized frequencies reveal broad tendencies and book-specific differences, but they do not provide sufficient evidence on their own. Their main value is to show that gendered representation in these novels is not simply a matter of completely different vocabularies, but of subtle differences in how common descriptive and action words are distributed across narrative contexts.
