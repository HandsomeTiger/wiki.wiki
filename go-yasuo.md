const (
	// MaxFileCount 压缩文件最大文件数
	MaxFileCount int = 1500
	// SingleFileMaxSize 单个文件解压和总文件解压不能超过10G
	SingleFileMaxSize uint64 = 10737418240
	// FileMaxSize 压缩文件解压出的总文件最大不能超过10G
	FileMaxSize int64 = 10737418240
)

// unzip 解压src到target文件夹
func unzip(src, target string) error {
	dir, err := os.Stat(target)
	if err != nil {
		return err
	}
	if !dir.IsDir() {
		return errors.New("unzip target path is not a directory")
	}
	fmt.Println("**********3")
	srcReader, err := zip.OpenReader(src)
	if err != nil {
		return err
	}
	defer srcReader.Close()

	if len(srcReader.File) > 1500 {
		//log.Error("[DeCompressZip]zipFile [%v] have too many files,count: [%v]", GetRelativePath(zipFile), len(r.File))
		return errors.New("文件太多")
	}
	var totalSize int64
	fmt.Println("**********4")
	for _, f := range srcReader.File {
		// Safety requirements, That's it.
		if strings.Contains(f.Name, "./") || strings.Contains(f.Name, ".\\") || strings.Contains(f.Name, "..") {
			//log.Error("[DeCompressZip] MatchString failed, zipFile [%v] dstFolder [%v] f.Name [%v] err[%v]", GetRelativePath(zipFile), GetRelativePath(dstFolder), f.Name, err)
			return fmt.Errorf("[LayerDeCompressZip] Prevent path traversal, fileName is: %v", f.Name)
		}
		if f.UncompressedSize64 > SingleFileMaxSize {
			return errors.New("单个文件过大")
		}
	}
	fmt.Println("**********5")
	for _, f := range srcReader.File {
		if totalSize > FileMaxSize {
			return errors.New("总写入文件过大")
		}
		fmt.Println("**********7")
		filename := f.Name
		targetPath := filepath.Join(target, filename)
		isExist, err := IsFileExist(targetPath)
		if err != nil {
			return err
		}
		fmt.Println("**********8")
		if isExist {
			return errors.New("文件已存在")
		}
		//
		if f.FileInfo().IsDir() {
			err = os.MkdirAll(targetPath, f.Mode())
			if err != nil {
				//log.Error("[DeCompressZip] MkdirAll failed,dstFile [%v] zipFile [%v] dstFolder [%v] f.Name [%v] err[%v]", GetRelativePath(dstFile), GetRelativePath(zipFile), GetRelativePath(dstFolder), f.Name, err)
				return err
			}
			continue
		}
		fmt.Println("**********9")
		dirpath := path.Dir(f.Name)
		isExist, err = IsFileExist(dirpath)
		if err != nil {
			return err
		}
		fmt.Println("**********10")
		if !isExist {
			err = os.MkdirAll(dirpath, 0750) // 目录赋予默认0750权限
			if err != nil {
				//log.Error("[DeCompressZipToXML] MkdirAll failed,path [%v] zipFile [%v] dstFolder [%v] f.Name [%v] err[%v]", GetRelativePath(path), GetRelativePath(zipFile), GetRelativePath(dstFolder), f.Name, err)
				return err
			}
		}
		fmt.Println("**********11")
		targetFile, err := os.Create(targetPath)
		if err != nil {
			return err
		}
		defer targetFile.Close()
		file, err := f.Open()
		if err != nil {
			return err
		}
		fmt.Println("**********12")
		defer file.Close()
		writeSize, err := io.Copy(targetFile, file)
		if err != nil {
			return err
		}
		fmt.Println("**********6")
		totalSize += writeSize
	}

	return nil
}
