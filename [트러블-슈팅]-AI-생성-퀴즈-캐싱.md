<h2>🔍 문제 상황</h2>
<p>퀴즈 서비스에서 AI(GPT-4o)를 활용하여 <strong>사용자가 요청한 주제 및 조건에 맞는 퀴즈를 생성</strong>하도록 설계되었음.</p>
<p>하지만 <strong>같은 유형의 퀴즈 요청이 반복되면서 AI 호출 비용이 과도하게 증가</strong>하고, <strong>응답 속도도 느려지는 문제</strong>가 발생.</p>
<h3>주요 문제점</h3>
<ol>
<li><strong>중복된 퀴즈 요청</strong>: 동일한 주제 및 조건으로 요청이 들어와도 매번 AI가 새롭게 퀴즈를 생성</li>
<li><strong>비용 증가</strong>: GPT-4o 호출이 잦아지면서 운영 비용이 급증</li>
<li><strong>응답 속도 저하</strong>: AI 호출로 인해 퀴즈 응답 시간이 지연</li>
</ol>
<h2>🔎 원인 분석</h2>
<p><strong>AI 호출이 불필요하게 중복 발생</strong></p>
<ul>
<li>퀴즈 서비스는 사용자가 자연어 입력을 통해 요청을 전달하지만, <strong>본질적으로 유사한 요청들이 많음</strong>
<ul>
<li>예: <code>&quot;태양에 대한 문제 2개 내줘&quot;</code>와 <code>&quot;태양 관련 퀴즈 2개 생성해줘&quot;</code>는 같은 의미</li>
</ul>
</li>
<li>하지만 기존 시스템에서는 작성된 프롬프트를 OpenAI에 전달하여 퀴즈를 생성하기에 <strong>같은 의미의 요청도 비용 발생</strong></li>
<li>그 결과, <strong>AI가 동일한 유형의 퀴즈를 계속 생성</strong>하게 되어 비용 증가 및 성능 저하 발생</li>
</ul>
<h2>해결 방안</h2>
<h3><strong>AI 데이터를 임베딩 기반으로 캐싱하여 비용 최적화하기</strong></h3>
<ul>
<li><strong>AI 퀴즈 생성 비용을 최소화하고 성능을 극대화하기 위해</strong> Redis를 활용한 캐싱 전략을 선택</li>
</ul>
<h2><strong>적용 결과 및 기대 효과</strong></h2>
<p>✔ <strong>반복적인 AI 호출을 줄이고, 동일한 퀴즈 요청은 캐싱된 데이터 사용</strong></p>
<p>✔ <strong>임베딩을 통해 유사한 퀴즈까지 재사용하여 AI 호출을 더욱 줄임</strong></p>
<p>✔ <strong>TTL을 활용하여 오래된 데이터 자동 삭제 → 메모리 최적화</strong></p>
<p>✔ <strong>기존 대비 90% 이상의 비용 절감 효과 기대 가능</strong></p>
<hr>
<h2>구현 과정</h2>
<h2><strong>1. AI 데이터 캐싱 방식</strong></h2>
<img width="604" alt="image" src="https://github.com/user-attachments/assets/cf19d2b9-d5a6-402a-bf00-8168f9de4b64" />
<h3><strong>1.1 퀴즈 데이터를 Redis에 저장</strong></h3>
<ul>
<li>사용자가 AI에게 퀴즈 생성을 요청하면, <strong>OpenAI의 GPT-4o를 호출하여 JSON 형식의 퀴즈 데이터를 생성</strong>.</li>
<li>생성된 퀴즈는 <strong>Redis의 Hash(<code>HSET</code>)</strong> 구조를 사용하여 저장됨.</li>
<li>퀴즈 요청 텍스트를 <strong>키(key)</strong>, 생성된 퀴즈 JSON을 <strong>필드(field)-값(value)</strong> 으로 저장.</li>
</ul>
<pre><code>Redis Hash 구조 (quiz_data)
--------------------------------------
Key: &quot;quiz_data&quot;
Field: &quot;태양에 관련된 문제 2개를 내줘&quot;
Value: &quot;{ 'quizzes': [ { 'content': '태양의 특징은?' } ] }&quot;
--------------------------------------
</code></pre>
<h3><strong>1.2 임베딩(Embedding) 기반 유사도 캐싱</strong></h3>
<p><strong>임베딩 모델 선택</strong></p>
<p><img src="attachment:c8cbda1a-e41c-4bb1-b316-d9242711ae22:image.png" alt="image.png"></p>
<ul>
<li><code>text-embedding-ada-002</code> 모델을 활용하여 <strong>퀴즈 요청 문장을 벡터(1536차원)로 변환</strong>.</li>
<li><strong><code>ada-002</code>는 비용 대비 성능이 가장 적절하다고 판단하여 선택</strong></li>
</ul>
<pre><code class="language-tsx">import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import OpenAI from 'openai';

@Injectable()
export class OpenAiService {
  private openai: OpenAI;
  logger: any;

  constructor(private readonly configService: ConfigService) {
    const apiKey = this.configService.get&lt;string&gt;('OPENAI_API_KEY');

    if (!apiKey) {
      console.log('OpenAI API Key가 설정되지 않았습니다. .env 파일을 확인하세요.');
      throw new Error('Missing OpenAI API Key');
    }

    this.openai = new OpenAI({ apiKey });
  }
	
	// ...
  async getEmbedding(text: string): Promise&lt;number[]&gt; {
    const response = await this.openai.embeddings.create({
      model: 'text-embedding-ada-002',
      input: text,
    });
    return response.data[0].embedding;
  }
}
</code></pre>
<p>해당 벡터를 <strong>Redis Hash구조</strong>에 저장하여 유사한 요청이 들어오면 기존 데이터를 활용할 수 있도록 함.</p>
<pre><code>Redis Hash 구조 (quiz_embeddings)
--------------------------------------
Key: &quot;quiz_embeddings&quot;
Field: &quot;태양에 관련된 문제 2개를 내줘&quot;
Value: &quot;[0.00046146, -0.028720235, 0.00552801, ... ]&quot;
--------------------------------------
</code></pre>
<h3><strong>1.3 새로운 퀴즈 요청이 들어오면 다음 과정 수행</strong></h3>
<ol>
<li>
<p>사용자의 자연어 퀴즈 요청을 <strong>OpenAI Embedding API를 활용하여 벡터화</strong>.</p>
</li>
<li>
<p>Redis의 <code>quiz_embeddings</code>에서 기존 벡터들과 <strong>코사인 유사도(Cosine Similarity) 비교</strong>.</p>
</li>
<li>
<p><strong>유사도가 0.9 이상이면 기존 <code>quiz_data</code>에서 퀴즈를 반환 (AI 호출 X)</strong>.</p>
<ol>
<li><strong>코사인 유사도(Cosine Similarity)는 1에 가까울수록 문장이 더 유사함.</strong></li>
<li><strong>0.9 이상이면 거의 동일한 의미</strong>로 해석 가능하므로, <strong>기존 퀴즈를 그대로 재사용 가능</strong>.</li>
</ol>
<pre><code class="language-tsx">export function cosineSimilarity(vecA: number[], vecB: number[]): number {
  const dotProduct = vecA.reduce((sum, a, i) =&gt; sum + a * vecB[i], 0);
  const magnitudeA = Math.sqrt(vecA.reduce((sum, a) =&gt; sum + a * a, 0));
  const magnitudeB = Math.sqrt(vecB.reduce((sum, b) =&gt; sum + b * b, 0));
  return dotProduct / (magnitudeA * magnitudeB);
}
</code></pre>
<pre><code class="language-tsx">// 임베딩 유사도 비교
async findSimilarQuiz(text: string): Promise&lt;any | null&gt; {
  const inputEmbedding = await this.openAiService.getEmbedding(text);
  const storedQuizzes = await this.redisService.hgetall('quiz_embeddings');

  let mostSimilarQuiz = null;
  let highestSimilarity = 0;

  for (const [quizText, vectorStr] of Object.entries(storedQuizzes)) {
    const storedVector = JSON.parse(vectorStr);
    const similarity = cosineSimilarity(inputEmbedding, storedVector);

    if (similarity &gt; highestSimilarity) {
      highestSimilarity = similarity;
      mostSimilarQuiz = quizText;
    }
  }
	// 0.9 이상의 유사도를 가진 퀴즈의 경우 반환
  if (highestSimilarity &gt;= 0.9) {
    return JSON.parse(await this.redisService.hget('quiz_data', mostSimilarQuiz));
  }

	// 0.9 이상의 유사도를 가진 퀴즈가 없다면 null 반환
  return null;
}
</code></pre>
</li>
<li>
<p><strong>유사한 퀴즈가 없으면 GPT-4o 호출 → Redis에 캐싱 후 반환</strong></p>
</li>
</ol>
<pre><code class="language-tsx">  async getAiQuiz(dto: CreateQuizWithAiDto): Promise&lt;CreateQuizWithAiResponseDto&gt; {
    const { text } = dto;

    // Redis에서 동일한 요청 캐싱 확인
    const cachedQuiz = await this.redisService.hget('quiz_data', text);
    if (cachedQuiz) {
      return CreateQuizWithAiResponseDto.fromAiResponse(JSON.parse(cachedQuiz));
    }

    // 유사한 퀴즈가 있는지 확인 (코사인 유사도 0.9 이상이면 사용)
    const similarQuiz = await this.findSimilarQuiz(text);
    if (similarQuiz) {
      return CreateQuizWithAiResponseDto.fromAiResponse(similarQuiz);
    }

    // AI 호출하여 퀴즈 생성
    const aiGeneratedQuiz = JSON.parse(await this.openAiService.generateQuiz(text));

    // Redis에 퀴즈 데이터 저장 + 벡터 임베딩 저장
    await this.storeQuizEmbedding(text, aiGeneratedQuiz);

    return CreateQuizWithAiResponseDto.fromAiResponse(aiGeneratedQuiz);
  }
</code></pre>
<h3>1.4 코사인 유사도에 따른 캐시 히트 설정</h3>
<ul>
<li><strong>코사인 유사도:</strong> 벡터로 변환된 두 개의 자연어 간에 의미적 유사성을 비교할 수 있게 해주는 계산 방식.</li>
<li>코사인 유사도 기준: 0.98
<ul>
<li>코사인 유사도는 1에 가까울수록 같은 의미의 자연어로 판단.</li>
<li>기존에는 유사도를 0.9로 설정했으나, 문장 간의 비교를 적절하게 수행하지 못하는 것을 파악.</li>
<li>따라서 0.98의 코사인 유사도를 갖고 있는 문장에 한해서만 캐싱된 데이터를 사용하게 함.</li>
</ul>
</li>
</ul>
<h3><strong>실제 데이터 예시</strong></h3>

문장1 | 문장2 | 코사인 유사도
-- | -- | --
태양에 대한 문제 2개 내줘 | 태양 관련 퀴즈 2개 생성해줘 | 0.985
태양 관련 퀴즈 2개 생성해줘 | 달 관련 문제 2개 내줘 | 0.89
오늘 날씨 알려줘 | 기온이 어때? | 0.82


<h3><strong>4.3 최종 비용 절감 효과</strong></h3>
<p><strong>AI 호출만 사용했을 때 비용</strong></p>
<ul>
<li>1,000회 퀴즈 요청 시
<ul>
<li>평균 비용: <strong>$0.006 × 1,000 = $6.00</strong></li>
</ul>
</li>
<li>10,000회 퀴즈 요청 시
<ul>
<li>평균 비용: <strong>$0.006 × 10,000 = $60.00</strong></li>
</ul>
</li>
</ul>
<p><strong>Redis 캐싱 + Embedding 사용 시 비용</strong></p>
<ul>
<li><strong>1,000회 퀴즈 요청 시</strong>
<ul>
<li>첫 100회만 AI 호출 (나머지는 캐싱) → <strong>약 $0.60</strong></li>
</ul>
</li>
<li><strong>10,000회 퀴즈 요청 시</strong>
<ul>
<li>첫 1,000회만 AI 호출 (나머지는 캐싱) → <strong>약 $6.00</strong></li>
</ul>
</li>
</ul>
<p>✔ <strong>캐싱을 적용하면 비용이 기존 대비 약 90~95% 절감됨</strong></p>
<hr>
<!-- notionvc: 54f22f31-983c-4935-9843-ca97d0511bde -->