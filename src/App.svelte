<script>
	// 1. データ（本来はCSVから読み込む部分）
	let books = [
		{ title: 'Svelte入門', author: '田中', status: '貸出中' },
		{ title: 'JavaScriptの基礎', author: '佐藤', status: '返却済' },
		{ title: 'HTMLデザイン', author: '鈴木', status: '返却済' },
		{ title: 'CSS魔法書', author: '田中', status: '貸出中' },
		{ title: 'Webの仕組み', author: '伊藤', status: '返却済' }
	];

	// 2. 検索条件（ここを bind する）
	let queryTitle = $state('');
	let queryAuthor = $state('');
	let queryStatus = $state(''); // '貸出中' か '返却済'

	// 3. 検索が「有効」かどうかのスイッチ
	let useTitle = $state(true);
	let useAuthor = $state(true);
	let useStatus = $state(true);

	// 4. 【本丸】フィルタリングロジック
	let filteredBooks = $derived(
		books.filter(book => {
			// タイトル検索：チェックがあり、かつ文字が入っている場合のみ判定
			if (useTitle && queryTitle) {
				if (!book.title.includes(queryTitle)) return false;
			}
			
			// 著者検索
			if (useAuthor && queryAuthor) {
				if (!book.author.includes(queryAuthor)) return false;
			}

			// ステータス検索（完全一致）
			if (useStatus && queryStatus) {
				if (book.status !== queryStatus) return false;
			}

			return true; // 全ての関門を突破したら「合格」
		})
	);
</script>

<div class="app">
	<h2>📚 図書検索システム</h2>

	<div class="search-panel">
		<div class="field">
			<label><input type="checkbox" bind:checked={useTitle} /> タイトル</label>
			<input bind:value={queryTitle} disabled={!useTitle} placeholder="本を選んで..." />
		</div>

		<div class="field">
			<label><input type="checkbox" bind:checked={useAuthor} /> 著者</label>
			<input bind:value={queryAuthor} disabled={!useAuthor} placeholder="人を選んで..." />
		</div>

		<div class="field">
			<label><input type="checkbox" bind:checked={useStatus} /> 状態</label>
			<select bind:value={queryStatus} disabled={!useStatus}>
				<option value="">すべて</option>
				<option value="貸出中">貸出中</option>
				<option value="返却済">返却済</option>
			</select>
		</div>
	</div>

	<p>結果：<strong>{filteredBooks.length}</strong> 件</p>

	<ul>
		{#each filteredBooks as book}
			<li>
				<span class="status {book.status === '貸出中' ? 'out' : 'in'}">{book.status}</span>
				<strong>{book.title}</strong> （{book.author} 著）
			</li>
		{/each}
	</ul>
</div>

<style>
	.app { font-family: sans-serif; max-width: 500px; margin: 20px auto; }
	.search-panel { background: #f9f9f9; padding: 15px; border-radius: 8px; border: 1px solid #ddd; }
	.field { margin-bottom: 10px; display: flex; flex-direction: column; }
	input, select { padding: 8px; border: 1px solid #ccc; border-radius: 4px; }
	ul { list-style: none; padding: 0; }
	li { padding: 10px; border-bottom: 1px solid #eee; }
	.status { font-size: 10px; padding: 2px 5px; border-radius: 4px; margin-right: 10px; color: white; }
	.out { background: #ff4d4d; } /* 貸出中（赤） */
	.in { background: #4caf50; }  /* 返却済（緑） */
</style>
