# 厨房小助手

<section class="assistant-hero">
  <div class="assistant-hero__content">
    <p class="assistant-hero__badge">多设备自适应 · 菜谱库 · 视频教学</p>
    <h2>为这个项目打造的厨房小助手网站</h2>
    <p>
      这里将 HowToCook 的菜谱能力整理成一个可视化网站入口：你可以按食材与厨具挑选菜谱，
      直接跳转到项目内的原始菜谱，并通过外部搜索快速找到教学视频。
    </p>
    <div class="assistant-hero__actions">
      <a class="assistant-button" href="#assistant-finder">开始挑选菜谱</a>
      <a class="assistant-button assistant-button--ghost" href="#assistant-feature">查看网站功能</a>
    </div>
  </div>
  <div class="assistant-hero__panel">
    <ul>
      <li>🥗 项目菜谱直达</li>
      <li>🔥 热量与营养速览</li>
      <li>🎥 教学视频快速搜索</li>
      <li>📱 多设备自适应布局</li>
    </ul>
  </div>
</section>

<section id="assistant-feature" class="assistant-section">
  <h3>网站功能概览</h3>
  <div class="assistant-grid">
    <article>
      <h4>按食材与厨具筛选</h4>
      <p>输入食材或菜名，选择厨具，即刻收敛菜谱范围。</p>
    </article>
    <article>
      <h4>营养与热量说明</h4>
      <p>以常见食材估算值为参考，帮助进行每日饮食规划。</p>
    </article>
    <article>
      <h4>项目菜谱直达</h4>
      <p>每张卡片都指向仓库内的菜谱文档，方便继续查看步骤。</p>
    </article>
  </div>
</section>

<section id="assistant-finder" class="assistant-section">
  <h3>按食物选择菜谱</h3>
  <div class="assistant-controls">
    <label>
      食材/菜名
      <input id="assistant-query" type="text" placeholder="例如：番茄、鸡胸、三文鱼" />
    </label>
    <label>
      厨具类型
      <select id="assistant-tool">
        <option value="all">不限</option>
        <option value="stove">灶台/炒锅</option>
        <option value="oven">烤箱</option>
        <option value="airfryer">空气炸锅</option>
        <option value="microwave">微波炉</option>
      </select>
    </label>
    <label>
      热量范围
      <select id="assistant-calorie">
        <option value="all">不限</option>
        <option value="low">≤ 300 kcal</option>
        <option value="mid">301 - 500 kcal</option>
        <option value="high">≥ 501 kcal</option>
      </select>
    </label>
    <button class="assistant-button" id="assistant-reset" type="button">重置筛选</button>
  </div>

  <div id="assistant-results" class="assistant-cards"></div>
</section>

<section class="assistant-section">
  <h3>多设备适配</h3>
  <div class="assistant-grid">
    <article>
      <h4>手机端</h4>
      <p>卡片纵向排列，方便单手浏览与筛选。</p>
    </article>
    <article>
      <h4>平板端</h4>
      <p>双栏布局同时展示筛选与推荐列表。</p>
    </article>
    <article>
      <h4>桌面端</h4>
      <p>多列卡片让菜谱、热量、视频入口一目了然。</p>
    </article>
  </div>
</section>

<section class="assistant-section">
  <h3>营养信息说明</h3>
  <div class="assistant-callout">
    <p>
      热量与营养信息为常见食材估算值，实际数值可能会因食材品牌、用油量、
      加工方式略有差异。建议结合自身需求与医生建议调整。
    </p>
  </div>
</section>

<script>
  const recipes = [
    {
      name: '西红柿炒鸡蛋',
      ingredients: ['番茄', '鸡蛋'],
      tool: 'stove',
      calories: 320,
      nutrition: '蛋白质 18g · 脂肪 20g · 碳水 14g',
      highlight: '快手家常菜，适合新手入门。',
      tutorial: '番茄炒出汁后倒入鸡蛋，快速翻炒至凝固。',
      recipeLink: 'dishes/vegetable_dish/西红柿炒鸡蛋.md',
      videos: {
        bilibili: 'https://search.bilibili.com/all?keyword=%E8%A5%BF%E7%BA%A2%E6%9F%BF%E7%82%92%E9%B8%A1%E8%9B%8B%20%E6%95%99%E5%AD%A6',
        youtube: 'https://www.youtube.com/results?search_query=%E8%A5%BF%E7%BA%A2%E6%9F%BF%E7%82%92%E9%B8%A1%E8%9B%8B%20recipe'
      }
    },
    {
      name: '空气炸锅鸡翅中',
      ingredients: ['鸡翅', '蒜', '辣椒粉'],
      tool: 'airfryer',
      calories: 420,
      nutrition: '蛋白质 28g · 脂肪 28g · 碳水 6g',
      highlight: '无需油炸，香酥多汁。',
      tutorial: '鸡翅腌制后空气炸锅 180°C 15 分钟，中途翻面。',
      recipeLink: 'dishes/semi-finished/空气炸锅鸡翅中/空气炸锅鸡翅中.md',
      videos: {
        bilibili: 'https://search.bilibili.com/all?keyword=%E7%A9%BA%E6%B0%94%E7%82%B8%E9%94%85%20%E9%B8%A1%E7%BF%85%E4%B8%AD',
        youtube: 'https://www.youtube.com/results?search_query=air%20fryer%20chicken%20wings'
      }
    },
    {
      name: '日式咖喱饭',
      ingredients: ['牛肉', '土豆', '胡萝卜'],
      tool: 'stove',
      calories: 560,
      nutrition: '蛋白质 26g · 脂肪 18g · 碳水 70g',
      highlight: '适合家庭份量，暖心主食。',
      tutorial: '牛肉炒香后与蔬菜炖煮，加入咖喱块溶化。',
      recipeLink: 'dishes/staple/日式咖喱饭/日式咖喱饭.md',
      videos: {
        bilibili: 'https://search.bilibili.com/all?keyword=%E6%97%A5%E5%BC%8F%E5%92%96%E5%96%B1%E9%A5%AD',
        youtube: 'https://www.youtube.com/results?search_query=Japanese%20curry%20rice'
      }
    },
    {
      name: '蒜香黄油虾',
      ingredients: ['虾', '蒜', '黄油'],
      tool: 'stove',
      calories: 380,
      nutrition: '蛋白质 24g · 脂肪 22g · 碳水 5g',
      highlight: '鲜香浓郁，适合配米饭。',
      tutorial: '黄油融化后加入蒜末与虾仁翻炒至变色。',
      recipeLink: 'dishes/aquatic/蒜香黄油虾/蒜香黄油虾.md',
      videos: {
        bilibili: 'https://search.bilibili.com/all?keyword=%E8%92%9C%E9%A6%99%E9%BB%84%E6%B2%B9%E8%99%BE',
        youtube: 'https://www.youtube.com/results?search_query=garlic%20butter%20shrimp'
      }
    },
    {
      name: '微波炉鸡蛋羹',
      ingredients: ['鸡蛋', '清水'],
      tool: 'microwave',
      calories: 260,
      nutrition: '蛋白质 14g · 脂肪 16g · 碳水 2g',
      highlight: '3 分钟早餐，口感嫩滑。',
      tutorial: '蛋液加水搅匀，微波炉低火 2-3 分钟。',
      recipeLink: 'dishes/vegetable_dish/鸡蛋羹/微波炉鸡蛋羹.md',
      videos: {
        bilibili: 'https://search.bilibili.com/all?keyword=%E5%BE%AE%E6%B3%A2%E7%82%89%20%E9%B8%A1%E8%9B%8B%E7%BE%B9',
        youtube: 'https://www.youtube.com/results?search_query=microwave%20steamed%20egg'
      }
    },
    {
      name: '烤鸡翅',
      ingredients: ['鸡翅', '蜂蜜', '酱油'],
      tool: 'oven',
      calories: 510,
      nutrition: '蛋白质 30g · 脂肪 30g · 碳水 18g',
      highlight: '适合聚会分享，甜咸可调。',
      tutorial: '鸡翅腌制后烤箱 200°C 20 分钟，中途刷酱。',
      recipeLink: 'dishes/meat_dish/烤鸡翅.md',
      videos: {
        bilibili: 'https://search.bilibili.com/all?keyword=%E7%83%A4%E9%B8%A1%E7%BF%85%20%E7%83%A4%E7%AE%B1',
        youtube: 'https://www.youtube.com/results?search_query=oven%20baked%20chicken%20wings'
      }
    }
  ];

  const queryInput = document.getElementById('assistant-query');
  const toolSelect = document.getElementById('assistant-tool');
  const calorieSelect = document.getElementById('assistant-calorie');
  const resetButton = document.getElementById('assistant-reset');
  const resultsContainer = document.getElementById('assistant-results');

  const calorieRanges = {
    low: value => value <= 300,
    mid: value => value > 300 && value <= 500,
    high: value => value >= 501,
    all: () => true
  };

  const renderRecipes = items => {
    resultsContainer.innerHTML = '';
    if (!items.length) {
      resultsContainer.innerHTML = '<p class="assistant-empty">暂时没有匹配的菜谱，请尝试其他关键词。</p>';
      return;
    }

    items.forEach(recipe => {
      const card = document.createElement('article');
      card.className = 'assistant-card';
      card.innerHTML = `
        <header>
          <h4>${recipe.name}</h4>
          <span>${recipe.calories} kcal</span>
        </header>
        <p class="assistant-card__ingredients">食材：${recipe.ingredients.join('、')}</p>
        <p class="assistant-card__nutrition">营养：${recipe.nutrition}</p>
        <p class="assistant-card__highlight">${recipe.highlight}</p>
        <p class="assistant-card__tutorial">教学提示：${recipe.tutorial}</p>
        <div class="assistant-card__links">
          <a href="${recipe.recipeLink}">查看项目菜谱</a>
          <a href="${recipe.videos.bilibili}" target="_blank" rel="noopener">Bilibili 搜索</a>
          <a href="${recipe.videos.youtube}" target="_blank" rel="noopener">YouTube 搜索</a>
        </div>
      `;
      resultsContainer.appendChild(card);
    });
  };

  const filterRecipes = () => {
    const query = queryInput.value.trim();
    const tool = toolSelect.value;
    const calorie = calorieSelect.value;

    const filtered = recipes.filter(recipe => {
      const matchesQuery = !query ||
        recipe.name.includes(query) ||
        recipe.ingredients.some(item => item.includes(query));
      const matchesTool = tool === 'all' || recipe.tool === tool;
      const matchesCalorie = calorieRanges[calorie](recipe.calories);
      return matchesQuery && matchesTool && matchesCalorie;
    });

    renderRecipes(filtered);
  };

  queryInput.addEventListener('input', filterRecipes);
  toolSelect.addEventListener('change', filterRecipes);
  calorieSelect.addEventListener('change', filterRecipes);
  resetButton.addEventListener('click', () => {
    queryInput.value = '';
    toolSelect.value = 'all';
    calorieSelect.value = 'all';
    filterRecipes();
  });

  renderRecipes(recipes);
</script>

<style>
  .assistant-hero {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
    padding: 2rem;
    border-radius: 24px;
    background: linear-gradient(135deg, rgba(255, 177, 153, 0.25), rgba(255, 223, 186, 0.35));
    margin-bottom: 2.5rem;
  }

  .assistant-hero__badge {
    display: inline-flex;
    font-size: 0.85rem;
    font-weight: 600;
    padding: 0.35rem 0.75rem;
    border-radius: 999px;
    background: rgba(255, 150, 114, 0.2);
  }

  .assistant-hero__content h2 {
    margin-top: 0.75rem;
    font-size: 1.75rem;
  }

  .assistant-hero__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1.5rem;
  }

  .assistant-hero__panel {
    background: #fff;
    border-radius: 18px;
    padding: 1.5rem;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  }

  .assistant-hero__panel ul {
    margin: 0;
    padding-left: 1rem;
  }

  .assistant-section {
    margin-bottom: 2.5rem;
  }

  .assistant-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.25rem;
  }

  .assistant-grid article {
    background: #fff;
    padding: 1.25rem;
    border-radius: 16px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
  }

  .assistant-controls {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1rem;
    background: #fff;
    padding: 1.5rem;
    border-radius: 16px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.05);
  }

  .assistant-controls label {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    font-weight: 600;
  }

  .assistant-controls input,
  .assistant-controls select {
    padding: 0.6rem 0.75rem;
    border-radius: 10px;
    border: 1px solid #d4d4d4;
    font-size: 0.95rem;
  }

  .assistant-button {
    border: none;
    background: #ff7b54;
    color: #fff;
    padding: 0.65rem 1.1rem;
    border-radius: 999px;
    font-weight: 600;
    text-decoration: none;
    cursor: pointer;
  }

  .assistant-button--ghost {
    background: transparent;
    border: 1px solid #ff7b54;
    color: #ff7b54;
  }

  .assistant-cards {
    margin-top: 1.5rem;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5rem;
  }

  .assistant-card {
    background: #fff;
    padding: 1.5rem;
    border-radius: 18px;
    box-shadow: 0 12px 24px rgba(0, 0, 0, 0.06);
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }

  .assistant-card header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
  }

  .assistant-card header span {
    font-weight: 700;
    color: #ff7b54;
  }

  .assistant-card__ingredients {
    font-weight: 600;
  }

  .assistant-card__highlight {
    background: rgba(255, 123, 84, 0.12);
    padding: 0.5rem 0.75rem;
    border-radius: 12px;
  }

  .assistant-card__links {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
  }

  .assistant-card__links a {
    color: #ff7b54;
    font-weight: 600;
    text-decoration: none;
  }

  .assistant-callout {
    background: #fff5f0;
    padding: 1rem 1.25rem;
    border-radius: 14px;
    border: 1px solid rgba(255, 123, 84, 0.2);
  }

  .assistant-empty {
    padding: 1rem;
    text-align: center;
    color: #666;
  }

  @media (max-width: 720px) {
    .assistant-hero {
      padding: 1.5rem;
    }

    .assistant-hero__content h2 {
      font-size: 1.5rem;
    }

    .assistant-controls {
      padding: 1rem;
    }
  }
</style>
