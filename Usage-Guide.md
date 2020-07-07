Nirjas is a fully dedicated python library to extract the comments and source code out of your file(s). The extracted comments can be processed in various ways to detect licenses, generate documentation, process info, etc.

Apart from that, the library serves you with all the required metadata about your Code, Comments and File(s)

<h2 align="center">You can use Nirjas for the following tasks</h2>

1. To extract comments out of a source file.
2. To extract comments out of a whole project directory (Each and every source file, one by one).
3. To get all the metadata regarding comments (Single line and Multiline) and file.
> The metadata includes comments line number(start & end), file name, language, blank lines, sloc, total lines, etc
4. To extract only the source code from a file(leaving all the comments)

***

<h1 align="center">Example Usage</h1>

- For help

```sh
nirjas -h
```
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1fnSkn9GZLn9aIQGbkQzLoBA-lp_BABM9" alt="Nirjas help" width="600"/>
</p>

- To extract comments from a single file

```sh
nirjas -p <path to file>
```
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1LdmluZeZGpFcucDVncm_CYx8WzQXqTV6" alt="Nirjas file" width="600"/>
</p>

- To extract comments from all the files in directory/sub-directory

```sh
nirjas -p <path to directory>
```
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1ig7h1l6UOGsc62zdg3gV6Wu2-KO1vjn4" alt="Nirjas directory" width="600"/>
</p>


- To extract only source code (excludes commented part) out of a file

```sh
nirjas -i <target file> -s <new file name including extension>
```
<p align="center">
  <img src="https://drive.google.com/uc?export=view&id=1L1GVU6KiuZB9jHtiXMN7UOiAAKFE1GkE" alt="Nirjas Source" width="600"/>
</p>

or for default file generation (default file: source.txt)

```sh
nirjas -i <target file>
```


***

If you encounter any bug in the usage, feel free to raise an [issue](https://github.com/fossology/Nirjas/issues).