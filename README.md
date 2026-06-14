# ⌨️ Bash

For working with remote servers that don't have a graphical interface, bash commands are convenient. They allow you to perform common actions, such as creating, editing, and deleting files and folders, from the command line. Here are some bash commands I used to complete tasks during my Quality Assurance training.


## task 1 
Working with files and directories
```
~                                     # домашняя директория
pwd                                   # Show current directory path
mkdir test1                           # создать директорию с именем test1
cd test1                              # перейти в директорию test1 
touch file{1,2,3}.txt.                # создать файлы 1,2,3
ls                                    # посмотреть содержимое директории
cd                                    # перейти в домашнюю директорию
mkdir test2                           # создать директорию test2
rmdir test2                           # удалить директорию test2 
cd mv ~/test1                         # вернуться в директорию test1
rm file2.txt                          # удалить file2 
mkdir test3                           # создать директорию test3
touch file{4,5}.txt                   # добавить два файла в директорию test3
cd ..                                 # вернуться в родительскую директорию
rmdir -rf test3                       # удалить директорию test3  
ls                                    # проверить что директория test3 удалена
mkdir test4                           # создать директорию test4
mv ~/test1/file{1,3}.txt ~/test4      # переместить file1.txt и file3.txt из директории test1 в директорию test4
echo line11 >> file1.txt              # добавить три строки в file1.txt
echo line12 >> file1.txt            
echo line13 >> file1.txt
cat file1.txt                         # посмотреть содержимое file1.txt
echo line31 >> file3.txt              # добавить три строки file3.txt
echo line32 >> file3.txt
echo line33 >> file3.txt
cat file1.txt file3.txt               # посмотреть содержимое file1.txt и file3.txt
nano file1.txt            # открыть редактор файла и заменить строки  file1.txt and file3.txt
nano file3.txt 

```
## task 2 
Editing files, checking and terminating processes, checking website availability.
```
mkdir test3                                   # создать директорию test3 
cd test3                                      # перейти в директорию test3 
echo -e "row1\nrow2\nrow3\nrow4" > file4.txt          # Добавить в test3 3 файла, каждый из которых должен содержать 4 строки
echo -e "row1\nrow2\nrow3\nrow4" > file5.txt  
echo -e "row1\nrow2\nrow3\nrow4" > file6.txt 
grep "row2" file5.txt                         # найти строку "row2" в file5.txt 
grep -R "row" .                               # найти строку "row" в директории test3
grep -c "row" file6.txt                       # Подсчитайте количество строк, содержащих слово "row" в файле file6.txt
find . -name "file5.txt"                      # найти file5.txt в директории test3 
find . -name "file5.txt" -delete              # с помощью команды find удалить файл text1
echo test > file4.txt                         # С помощью команды echo добавьте слово "test" в файл file4.txt.
sed 's/test/fail/g' file4.txt                 # Замените слово "test" в файле file4.txt на "fail".
echo test >> file4.txt                        # Добавьте слово "test" в файл file4.txt, чтобы сохранить его содержимое.
ps aux                                        # Vпоказывает все запущенные процессы 
kill 666                                      # убить процесс 666
ping artsiomrusau.com                         # проверка доступности ресурса artsiomrusau.com 
ping -c 5 artsiomrusau.com                    # отправляет опреденное кол-во пакетов на сайт artsiomrusau.com 
                               
```