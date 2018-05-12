# 中間言語について
## 現在の仕様
int型の配列のなかに格納されている。基本的に 命令 引数 の順に並ぶ。

- 何も引数を取らない命令  
    **inbox**, **outbox**
    ```
    {command}
    ```

- 数字のみ引数に取る命令  
    **jumpifzero**, **jumpifneg**, **jump**, **:**
    ```
    {command} i_num {number}
    ```

- 文字を引数に取る唯一の命令  
    **get**
    ```
    {command} i_char {character}
    {command} i_num {number}
    ```

- アドレスを引数に取る命令  
    **copyfrom**, **copyto**, **add**, **sub**, **bump+**, **bump-**
    ```
    {command} i_num {number}
    {command} i_open i_num {number} i_close
    ```

## 現在の仕様の問題点
現在の仕様では、一つの命令と引数の組のながさが不揃いである。
そのため処理が複雑になり、バグの温床になっている。

そこで、新しい形式を検討している。

### 新形式案
すべての命令で
```
{command} {argument}
```
{argument} 内には、i_pass, 数字, 文字が入る。
i_open i_close の代わりに別の命令コードを割り当てる。

こうすることで、すべての命令を一様に処理できる。
