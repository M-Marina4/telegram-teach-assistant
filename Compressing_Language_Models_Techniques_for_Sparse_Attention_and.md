# Compressing Language Models: Techniques for Sparse Attention and Memory Compression

**Audience:** undergraduate CS students  
**Duration:** 60 minutes  
**Language:** English  

---
## Summary

This lecture discusses the need for compressing large language models (LLMs) due to their increasing usage and associated costs. Techniques for compressing models include sparse attention patterns, internal memory components, approximate softmax, learnable decomposition, and quantization. The Sparse Transformer model is presented as an example of effective sparse attention. The lecture also covers the challenges of serving LLMs and the importance of sparse attention design principles.

---
## Concept Map

1. Main Concepts:
   - Large Language Models (LLMs) (Slide 3)
   - Need for compressing LLMs (Slide 1, Slide 3)
   - LLM Bottlenecks (Slide 7, Slide 8)
   - Compressing Models (Slide 11)
   - Sparse Attention Patterns (Slide 12, Slide 13)
   - Internal Memory Components (Slide 12)
   - Approximate Softmax (Slide 12)
   - Learnable Decomposition (Slide 12)
   - Quantization (Slide 12)
   - Sparse Transformer (Slide 13, Slide 15, Slide 16, Slide 17)
   - Softmax function (Slide 18)
   - Serving LLMs (Slide 7)
   - Challenges of serving LLMs (Slide 7)

2. Key Terms and Definitions:
   - Large Language Models (LLMs)
   - Compression
   - Sparse Attention Patterns
   - Internal Memory Components
   - Approximate Softmax
   - Learnable Decomposition
   - Quantization
   - Sparse Transformer
   - Softmax function
   - Serving LLMs
   - Bottlenecks

3. Prerequisite Knowledge:
   - Basics of Machine Learning and Deep Learning
   - Understanding of Neural Network Architectures
   - Familiarity with Attention Mechanisms in NLP
   - Basic Concepts of Compression Techniques.

---
## Teaching Plan

**Teaching Plan: Compressing Large Language Models**

**Learning Objectives:**
1. Understand the motivation and importance of compressing Large Language Models (LLMs) [Slides 1-3].
2. Learn various techniques for compressing LLMs, including sparse attention patterns, internal memory components, approximate softmax, learnable decomposition, and quantization [Slides 11-12, Web 1, 2, and 5].
3. Analyze the Sparse Transformer model as an effective implementation of sparse attention [Slides 13-16, Web 1].

**Duration:** 60 minutes

**Timed Breakdown:**

| Time          | Activity

[Slides 1-3] Introduction to Compressing LLMs
[Slides 4-5] LLMs at Scale and Their Costs
[Slides 6-7] LLMs on Consumer Hardware
[Slides 8-10] Attention Bottleneck
[Slides 11-12] Techniques for Compressing LLMs
[Slides 13-16] Sparse Transformer Model
[Exercise] Applying Compression Techniques

[Slide 1]
Erik Arakelyan 2025
Compressing LLMs

[Slide 2]
Overview
Introduction 	[Slides]
The Need for compression 	[Slides]
LLM Bottlenecks 	[Slides]
Compressing Models 	[Slides]

[Slide 3]
LLMs at scale
[Slides 4-5]
• More people have access to LLMs
• More calls/tokens per person
• Need for optimal serving

[Slide 4]
LLM training is costly [Slides]

[Slide 5]
LLM inference costs deflate [Slides]

[Slide 6]
LLMs on consumer hardware [Slides]

[Slide 7]
Why is serving LLMs hard ? [Slides]

[Slide 8]
Attention bottleneck
[Slides 9-10]
• Attention is Quadratic 	[Web 1]
• Attention computation dominates inference 	[Web 1]
• Softmax function can be a bottleneck 	[Web 1]

[Slide 11]
Compressing Models
[Slides 12]

[Slide 12]
How to Compress Attention
[Slides 12]
• Use varying sparse attention patterns 	[Web 1, 2]
• Use internal memory components 	[Web 5]
• Approximate Softmax 	[Web 5]
• Learnable decomposition or matrix factorization 	[Web 1]
• Quantization 	[Web 5]

[Slide 13]
Sparse Transformer (Child et al. 2019) [Web 1]

[Slide 14]
Sparse Transformer (Child et al. 2019)

[Slide 15]
Sparse Transformer (Child et al. 2019)
Attend(X, S) = (a (xi, Si))i∈{1,…,n}
a (xi, Si) = softmax (Wqxi) KT Si d VSi
KSi = (Wkxj)j∈Si
VSi = (Wvxj)j∈Si

[Slide 16]
Sparse Transformer (Child et al. 2019)
• One factorized attention pattern in two dimensions
• One head attends to the previous locations
• The other head attends to every location
• Strided Attention

**Further Reading:**
1. Efficient Attention Mechanisms for Large Language Models: <https://arxiv.org/html/2507.19595v2>
2. Mixture of Sparse Attention: Content-Based Learnable Sparse: <https://arxiv.org/html/2505.00315v1>
3. Unleashing the Potential of Sparse Attention on Long-term Dependencies: <https://arxiv.org/html/2601.17836v1>
4. 4 Popular Model Compression Techniques Explained: <https://xailient.com/blog/4-popular-model-compression-techniques-explained/>
5. Deep Compression: Compressing Deep Neural Networks with Pruning, Trained Quantization and Huffman Coding: <https://arxiv.org/abs/1510.00149>
6. A Comprehensive Survey on Model Quantization for Deep Neural Networks in Image Classification: <https://dl.acm.org/doi/10.1145/3623402>

**Exercise:** Apply the discussed compression techniques to a given LLM and evaluate their impact on inference time and model size.

---
## Web Resources

1. Efficient Attention Mechanisms for Large Language Models: A
   URL: https://arxiv.org/html/2507.19595v2
   ... Language Models that incorporate efficient attention mechanisms, including both uniform efficient architectures and hybrid models that integrate .…
2. Mixture of Sparse Attention: Content-Based Learnable Sparse
   URL: https://arxiv.org/html/2505.00315v1
   Specifically, we evaluate MoSA on a language modeling task by starting with dense baselines and incrementally sparsifying the attention.…
3. Unleashing the Potential of Sparse Attention on Long-term
   URL: https://arxiv.org/html/2601.17836v1
   ... is proposed and incorporated into the attention computation to enable more accurate modeling of complex temporal relationships between behaviors.…
4. 4 Popular Model Compression Techniques Explained | Xailient
   URL: https://xailient.com/blog/4-popular-model-compression-techniques-explained/
   Quantization compresses the original network by reducing the number of bits required to represent each weight. For example, the weights can be quantiz…
5. [1510.00149] Deep Compression: Compressing Deep Neural Networks with Pruning, Trained Quantization and Huffman Coding
   URL: https://arxiv.org/abs/1510.00149
   February 15, 2016 - Pruning, reduces the number of connections by 9x to 13x; Quantization then reduces the number of bits that represent each connecti…
6. A Comprehensive Survey on Model Quantization for Deep Neural Networks in Image Classification | ACM Transactions on Intelligent Systems and Technology
   URL: https://dl.acm.org/doi/10.1145/3623402
   Quantization approximates the numerical network components with low bit-width precision [17, 21–25, 42]. For instance, 32-bit floating-point weights c…

---
## Email Body

Subject: Compressing Large Language Models: Teaching Package and Overview

Dear [Recipient's Name],

I'm excited to share our teaching package on "Compressing Large Language Models: Techniques for Sparse Attention and Memory Compression." This 60-minute lecture is specifically designed for undergraduate Computer Science students.

In this package, we cover the motivation and importance of compressing Large Language Models (LLMs), focusing on techniques such as sparse attention patterns, internal memory components, approximate softmax, learnable decomposition, and quantization. Students will learn about these methods through engaging slides [Slides 1-3] and supplementary resources [Web 1, 2, and 5].

Key features of this teaching package include:

1. Understanding the motivation and importance of compressing LLMs, including the impact on serving more users and optimizing resource usage [Slides 1-3].
2. In-depth exploration of various techniques for compressing LLMs, providing a solid foundation for further study in this field.
3. Analysis of the Sparse Transformer model as an effective implementation of sparse attention [Slides 13-16, Web 1].

The lecture is structured as follows:

| Time          | Activity                                                    |
|---------------|-------------------------------------------------------------|
| [Slides 1-3]   | Introduction to Compressing LLMs                            |
| [Slides 4-5]   | LLMs at Scale and Their Costs                               |
| [Slides 6-7]   | LLMs on Consumer Hardware                                   |
| [Slides 8-10]  | Attention Bottleneck                                        |
| [Slides 11-12] | Techniques for Compressing LLMs                             |
| [Slides 13-16] | Sparse Transformer Model                                     |
| [Exercise]    | Applying Compression Techniques                             |

Please feel free to reach out if you have any questions or need additional information. I'm confident that this teaching package will provide valuable insights and practical knowledge for your students.

Best regards,

[Your Name]
[Your Institution]