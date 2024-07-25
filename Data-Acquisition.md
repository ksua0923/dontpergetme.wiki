여행지 분위기 기반 향수 추천 시스템이니만큼, 저희에게 필요한 데이터는 여행지 분위기 키워드와 향수에 대한 데이터였습니다. 그래서 여행지와 향수 둘로 나누어 설명하겠습니다.

## Travel Destinations

### Web Crawling

<img src="https://github.com/user-attachments/assets/fe16cfbf-f5a8-4cf2-80e8-6fa4d701d85e" width="600px;">

resonance라는 사이트에서, 2024 World’s Best Cities 페이지의 Top 100 도시명을 크롤링해왔습니다. Streamlit 사용을 위해 국가명도 따로 크롤링 해왔습니다.

### Prompting

<img src="https://github.com/user-attachments/assets/36a3de10-1b8c-4541-9682-cf91c0180127" width="600px;">

도시의 Mood를 잘 설명하는 데이터가 없어서, 직접 생성해야겠다는 결론을 내렸습니다. 따라서, ChatGPT-3.5-turbo API를 통해 도시의 Mood를 상세히 설명해 달라는 텍스트 데이터를 만들었습니다.

ChatGPT에게 도시명과 쿼리문을 주고, 직접 도시 무드 쿼리문을 생성해내라는 프롬프팅을 진행했습니다. 다음은 저희가 설계한 프롬프트입니다:

```python
messages=[
	{"role": "system", "content": "You are a helpful tourist assistant."},
	{"role": "user", 
   "content": '''
            When describing a city as a tourist destination, please provide a detailed description that includes its overall atmosphere, historical and cultural significance, and any distinctive features that contribute to the city's character.

            Here's an example that best represents the features of New York as a tourist destination:
    
	            New York City, often referred to as "The Big Apple," is a vibrant metropolis known for its fast-paced lifestyle, iconic skyline, and cultural diversity. 
              The city's atmosphere is electric, with bustling streets, bright lights, and an ever-present sense of movement. 
              Its skyline is dominated by towering skyscrapers, including the Empire State Building and One World Trade Center. 
              Times Square epitomizes the energy of the city, with its dazzling lights and bustling crowds. 
              Central Park provides a green oasis amidst the urban landscape, offering a place for relaxation and recreation. 
              The Statue of Liberty stands as a symbol of freedom and democracy, welcoming visitors from around the world. 
              New York is also renowned for its cultural institutions, such as the Metropolitan Museum of Art and Broadway theaters, where world-class performances take place. 
              The diverse neighborhoods, from the historic charm of Greenwich Village to the vibrant streets of Chinatown, reflect the city's multicultural fabric. 
              The fast-paced atmosphere, coupled with the city's role as a global hub for finance, fashion, and media, creates a unique and dynamic environment.

            Please use this format and style to describe the characteristics of {city} as a tourist destination.
		    '''},
 {"role": "user", "content": query}
]
```

- 원하는 질문을 하고, 원하는 답변에 대한 예시를 프롬프트에 직접 넣어주었습니다.

## Perfumes

### Web Crawling

<img src="https://github.com/user-attachments/assets/d5da3554-c8f9-4db6-a6f8-73ed2cc3d36d" width="600px;">

이후, 프래그란티카(Fragrantica)에서 향수를 크롤링해 왔습니다. 해당 사이트는 향수에 대한 백과사전 페이지라고 볼 수도 있는데, 이곳에서 향수명, 향수 회사명, 향수 이미지, 향수가 어울릴만한 성별, Main Accords, Notes들을 크롤링 해왔습니다.