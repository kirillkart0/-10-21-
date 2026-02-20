import sys
from collections import defaultdict, deque

def normalize(word):
    """Приводит слово к нижнему регистру и оставляет только буквы и апострофы."""
    return ''.join(ch.lower() for ch in word if ch.isalpha() or ch == "'")

def find_pairs(words_list):
    """
    Находит все пары похожих слов, используя хэши.
    Возвращает список рёбер (индекс1, индекс2) для графа похожести.
    """
    n = len(words_list)
    if n < 2:
        return []
    
    # Словарь: слово -> список индексов, где оно встречается
    word_to_indices = defaultdict(list)
    for idx, w in enumerate(words_list):
        word_to_indices[w].append(idx)
    
    edges = set()
    
    # 1. Одинаковые слова (автоматически в одной группе)
    for indices in word_to_indices.values():
        if len(indices) > 1:
            for i in range(len(indices)):
                for j in range(i + 1, len(indices)):
                    # Сохраняем ребро как кортеж индексов
                    edges.add((indices[i], indices[j]))
    
    # 2. Поиск похожих слов
    # Для каждого уникального слова пытаемся сгенерировать его вариации и ищем совпадения
    unique_words = list(word_to_indices.keys())
    word_to_unique_idx = {w: i for i, w in enumerate(unique_words)}
    
    # Для быстрого поиска: уникальное слово -> его индекс в unique_words
    # и сразу будем искать среди всех уникальных слов
    
    # Проходим по всем уникальным словам
    for i in range(len(unique_words)):
        w1 = unique_words[i]
        len1 = len(w1)
        
        # Пропускаем слова длины 1 при проверке на похожесть (кроме случая одинаковых слов, который уже обработан)
        if len1 <= 1:
            continue
        
        # Генерируем все возможные "похожие" шаблоны для w1
        patterns = {}
        
        # Тип 1: Одинаковая длина, отличаются в одной букве
        # Генерируем шаблоны с заменой на '*'
        for pos in range(len1):
            pattern = w1[:pos] + '*' + w1[pos+1:]
            patterns[pattern] = ('replace', pos, w1[pos])
        
        # Тип 2: Добавление 'e' или 's' в конец (w1 короче на 1, чем w2)
        # Это для случая, когда w1 - короткое, а мы ищем длинное
        # Мы сгенерируем шаблоны, где в конце добавлены e/s, но для поиска нам нужно будет искать точное совпадение
        
        # Для случая, когда w1 длиннее на 1 (т.е. w1 = w2 + 'e' или w1 = w2 + 's')
        # Мы можем сгенерировать шаблон удаления последнего символа
        if len1 > 1 and w1[-1] in ('e', 's'):
            # Если последняя буква e или s, то возможно это длинное слово
            # Соответствующее короткое слово будет без последней буквы
            short_word = w1[:-1]
            if len(short_word) >= 1:  # Не рассматриваем слова длины 0
                # Мы не генерируем шаблон, а сразу будем искать short_word в словаре
                pass  # Обработаем отдельно
        
        # Теперь для текущего w1 ищем все w2, которые могут быть похожи
        # Проверяем другие уникальные слова
        for j in range(i + 1, len(unique_words)):
            w2 = unique_words[j]
            len2 = len(w2)
            
            # Пропускаем, если оба слова длины 1 (но они уже могли быть связаны как одинаковые)
            if len1 <= 1 and len2 <= 1:
                continue
            
            # Проверка на похожесть
            similar = False
            
            # Случай 1: Одинаковая длина
            if len1 == len2:
                diff_count = 0
                for k in range(len1):
                    if w1[k] != w2[k]:
                        diff_count += 1
                        if diff_count > 1:
                            break
                if diff_count == 1:
                    similar = True
            
            # Случай 2: Разная длина на 1
            elif abs(len1 - len2) == 1:
                # Длинное слово должно оканчиваться на 'e' или 's'
                longer, shorter = (w1, w2) if len1 > len2 else (w2, w1)
                if longer[-1] in ('e', 's') and longer[:-1] == shorter:
                    similar = True
            
            if similar:
                # Связываем все индексы w1 со всеми индексами w2
                for idx1 in word_to_indices[w1]:
                    for idx2 in word_to_indices[w2]:
                        edges.add((idx1, idx2))
    
    return list(edges)

class DSU:
    """Система непересекающихся множеств для объединения индексов слов."""
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]
            x = self.parent[x]
        return x
    
    def union(self, x, y):
        xr, yr = self.find(x), self.find(y)
        if xr == yr:
            return
        if self.rank[xr] < self.rank[yr]:
            self.parent[xr] = yr
        elif self.rank[xr] > self.rank[yr]:
            self.parent[yr] = xr
        else:
            self.parent[yr] = xr
            self.rank[xr] += 1

def solve():
    data = sys.stdin.read().splitlines()
    if not data:
        return
    
    k = int(data[0].strip())
    
    # Читаем текст до пустой строки
    text_lines = []
    for line in data[1:]:
        if line.strip() == "":
            break
        text_lines.append(line)
    
    # Нормализуем все слова
    raw_words = []
    for line in text_lines:
        # Разбиваем по пробелам, но нужно учесть, что знаки препинания прилипают к словам
        # Проще разбить по пробелам и потом нормализовать каждую часть
        parts = line.split()
        for p in parts:
            if p:  # Непустая строка
                norm = normalize(p)
                if norm:  # Если после нормализации что-то осталось
                    raw_words.append(norm)
    
    words = raw_words
    n = len(words)
    
    if n == 0:
        return
    
    # Шаг 1: Находим все пары похожих слов
    edges = find_pairs(words)
    
    # Шаг 2: Строим группы (компоненты связности) через DSU
    dsu = DSU(n)
    for u, v in edges:
        dsu.union(u, v)
    
    # Шаг 3: Собираем группы
    # group_id -> список индексов слов
    groups = defaultdict(list)
    for idx in range(n):
        root = dsu.find(idx)
        groups[root].append(idx)
    
    # Шаг 4: Для каждой группы определяем представителя (мин. слово лексикографически)
    group_rep = {}
    for root, indices in groups.items():
        min_word = min(words[idx] for idx in indices)
        group_rep[root] = min_word
    
    # Шаг 5: Подсчет контекстной частоты
    # Сначала создаем маппинг: индекс слова -> корень его группы
    idx_to_root = [dsu.find(i) for i in range(n)]
    
    # Словарь для подсчета: root -> множество индексов слов, которые имеют соседа из той же группы
    # Используем множество, чтобы каждое вхождение учитывалось только один раз,
    # даже если у него несколько соседей из группы.
    context_count_per_root = defaultdict(set)
    
    # Для каждого слова проверяем его окно
    for i in range(n):
        current_root = idx_to_root[i]
        # Проверяем соседей слева и справа в пределах K
        found_neighbor = False
        for j in range(max(0, i - k), min(n, i + k + 1)):
            if j == i:
                continue
            if idx_to_root[j] == current_root:
                found_neighbor = True
                break
        if found_neighbor:
            context_count_per_root[current_root].add(i)
    
    # Шаг 6: Формируем результаты
    results = []
    for root, indices_set in context_count_per_root.items():
        freq = len(indices_set)
        if freq > 0:
            rep = group_rep[root]
            results.append((rep, freq))
    
    # Сортировка: по убыванию частоты, затем по алфавиту представителя
    results.sort(key=lambda x: (-x[1], x[0]))
    
    # Вывод
    for rep, freq in results:
        print(f"{rep}: {freq}")

if __name__ == "__main__":
    solve()
