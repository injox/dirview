#!/usr/bin/python3


#############################################################################
##
## Copyright (C) 2017 Riverbank Computing Limited.
## Copyright (C) 2017 Hans-Peter Jansen <hpj@urpla.net>
## Copyright (C) 2010 Nokia Corporation and/or its subsidiary(-ies).
## All rights reserved.
##
## This file is part of the examples of PyQt.
##
## $QT_BEGIN_LICENSE:BSD$
## You may use this file under the terms of the BSD license as follows:
##
## "Redistribution and use in source and binary forms, with or without
## modification, are permitted provided that the following conditions are
## met:
##   * Redistributions of source code must retain the above copyright
##     notice, this list of conditions and the following disclaimer.
##   * Redistributions in binary form must reproduce the above copyright
##     notice, this list of conditions and the following disclaimer in
##     the documentation and/or other materials provided with the
##     distribution.
##   * Neither the name of Nokia Corporation and its Subsidiary(-ies) nor
##     the names of its contributors may be used to endorse or promote
##     products derived from this software without specific prior written
##     permission.
##
## THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
## "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
## LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
## A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
## OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
## SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
## LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
## DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
## THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
## (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
## OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE."
## $QT_END_LICENSE$
##
#############################################################################

import sys
import os
from PyQt5.QtCore import (QCommandLineOption, QCommandLineParser,
                          QCoreApplication, QDir, QT_VERSION_STR, QSortFilterProxyModel, pyqtSignal, QThread,
                          QModelIndex, QEvent, Qt, QPersistentModelIndex, QAbstractItemModel, QObject, )
from PyQt5.QtGui import QPainter, QMouseEvent
from PyQt5.QtWidgets import (QApplication, QFileIconProvider, QFileSystemModel,
                             QTreeView, QLineEdit, QWidget, QVBoxLayout, QStyledItemDelegate, QStyleOptionViewItem,
                             QStyleOptionButton, QStyle)


class FolderSizeWorker(QThread):
    finished = pyqtSignal(str, 'qlonglong', QPersistentModelIndex)

    def __init__(self, folder_path: str, persistent_index: QPersistentModelIndex):
        super().__init__()
        self.folder_path = folder_path
        self.p_index = persistent_index

    def run(self):
        total_size = 0
        try:
            for dirpath, dirnames, filenames in os.walk(self.folder_path):
                if any(p in dirpath.split(os.sep) for p in ['proc', 'sys', 'dev', 'run']):
                    continue

                for f in filenames:
                    fp = os.path.join(dirpath, f)
                    try:
                        if os.path.exists(fp) and not os.path.islink(fp):
                            total_size += os.path.getsize(fp)
                    except (OSError, PermissionError):
                        continue
        except Exception:
            pass

        self.finished.emit(self.folder_path, total_size, self.p_index)


class FolderSizeDelegate(QStyledItemDelegate):
    def __init__(self, parent: QObject | None=None):
        super().__init__(parent)
        self.calculated_sizes = {}  # посчитанные размеры
        self.loading_folders = set()  # в процессе расчёта
        self.workers = []  # активные потоки

    def format_size(self, size_bytes) -> str:
        for unit in ['B', 'KB', 'MB', 'GB', 'TB']:
            if size_bytes < 1024.0:
                return f"{size_bytes:.1f} {unit}"
            size_bytes /= 1024.0
        return f"{size_bytes:.1f} TB"

    def get_dir_path(self, index) -> str | None:
        proxy = index.model()
        if hasattr(proxy, 'mapToSource'):
            src_index = proxy.mapToSource(index)
            file_model = proxy.sourceModel()
            if file_model.isDir(src_index):
                return file_model.filePath(src_index)
        return None

    def paint(self, painter: QPainter | None, option: QStyleOptionViewItem, index: QModelIndex):
        if index.column() == 1:
            dir_path = self.get_dir_path(index)

            if dir_path:
                if painter is None:
                    return

                QApplication.style().drawControl(QStyle.CE_ItemViewItem, option, painter)

                # если уже посчитана или в процессе
                if dir_path in self.calculated_sizes or dir_path in self.loading_folders:
                    display_text = self.calculated_sizes[
                        dir_path] if dir_path in self.calculated_sizes else "in progress..."

                    painter.save()
                    painter.setFont(option.font)

                    if option.state & QStyle.State_Selected:
                        painter.setPen(option.palette.highlightedText().color())
                    else:
                        painter.setPen(option.palette.text().color())

                    text_rect = option.rect.adjusted(0, 0, -5, 0)

                    painter.drawText(text_rect, Qt.AlignRight | Qt.AlignVCenter, display_text)
                    painter.restore()
                    return

                # если не считали
                button_option = QStyleOptionButton()
                button_option.rect = option.rect.adjusted(2, 2, -2, -2)
                button_option.text = "update"
                button_option.state = QStyle.State_Enabled

                QApplication.style().drawControl(QStyle.CE_PushButton, button_option, painter)
                return

        super().paint(painter, option, index) # для файлов и остальных колонок

    def editorEvent(self, event: QEvent, model: QAbstractItemModel, option: QStyleOptionViewItem, index: QModelIndex):
        if index.column() == 1 and (
                event.type() == QEvent.MouseButtonRelease or event.type() == QEvent.MouseButtonPress):
            if isinstance(event, QMouseEvent) and event.button() == Qt.LeftButton:

                if event.type() == QEvent.MouseButtonRelease:
                    dir_path = self.get_dir_path(index)

                    if dir_path and dir_path not in self.calculated_sizes and dir_path not in self.loading_folders:
                        self.loading_folders.add(dir_path)

                        p_index = QPersistentModelIndex(index)

                        worker = FolderSizeWorker(dir_path, p_index)
                        worker.finished.connect(self.on_size_calculated)
                        self.workers.append(worker)
                        worker.start()

                        proxy = index.model()
                        proxy.dataChanged.emit(index, index)

                        if self.parent():
                            self.parent().viewport().update()

                return True

        return super().editorEvent(event, model, option, index)

    def on_size_calculated(self, path, size_bytes, p_index):
        self.calculated_sizes[path] = self.format_size(size_bytes)
        if path in self.loading_folders:
            self.loading_folders.remove(path)

        if p_index.isValid():
            proxy = p_index.model()
            current_index = QModelIndex(p_index)
            proxy.dataChanged.emit(current_index, current_index)

        for w in self.workers[:]:
            if w.isFinished():
                w.quit()
                w.wait()
                self.workers.remove(w)

        if self.parent():
            self.parent().viewport().update()

app = QApplication(sys.argv)

QCoreApplication.setApplicationVersion(QT_VERSION_STR)
parser = QCommandLineParser()
parser.setApplicationDescription("Qt Dir View Example")
parser.addHelpOption()
parser.addVersionOption()

dontUseCustomDirectoryIconsOption = QCommandLineOption('c',
        "Set QFileIconProvider.DontUseCustomDirectoryIcons")
parser.addOption(dontUseCustomDirectoryIconsOption)
parser.addPositionalArgument('directory', "The directory to start in.")
parser.process(app)
try:
    rootPath = parser.positionalArguments().pop(0)
except IndexError:
    rootPath = None

model = QFileSystemModel()
model.setFilter(QDir.AllEntries | QDir.NoDotAndDotDot | QDir.Hidden)
model.setRootPath(QDir.rootPath())
if parser.isSet(dontUseCustomDirectoryIconsOption):
    model.iconProvider().setOptions(
            QFileIconProvider.DontUseCustomDirectoryIcons)

proxy_model = QSortFilterProxyModel()
proxy_model.setSourceModel(model)
proxy_model.setFilterCaseSensitivity(0)
proxy_model.setFilterKeyColumn(0)
proxy_model.setRecursiveFilteringEnabled(True)

search_field = QLineEdit()
search_field.setPlaceholderText("Введите имя файла или папки для фильтрации...")
search_field.setClearButtonEnabled(True)
search_field.textChanged.connect(proxy_model.setFilterFixedString)

def on_directory_loaded(path: str) -> None:
    if path == target_path:
        src_index = model.index(target_path)
        if src_index.isValid():
            proxy_root_index = proxy_model.mapFromSource(src_index)
            if proxy_root_index.isValid():
                tree.scrollTo(proxy_root_index)
                tree.setCurrentIndex(proxy_root_index)
                tree.setExpanded(proxy_root_index, True)
        model.directoryLoaded.disconnect(on_directory_loaded)

tree = QTreeView()
tree.setModel(proxy_model)
size_delegate = FolderSizeDelegate(tree)
tree.setItemDelegate(size_delegate)
tree.setEditTriggers(QTreeView.NoEditTriggers)

if rootPath is not None:
    target_path = QDir.cleanPath(rootPath)
else:
    target_path = QDir.homePath()

model.directoryLoaded.connect(on_directory_loaded)
model.setRootPath(target_path)

# Demonstrating look and feel features.
tree.setAnimated(False)
tree.setIndentation(20)
tree.setSortingEnabled(True)

screen = QApplication.primaryScreen()
availableGeometry = screen.availableGeometry()


main_window = QWidget()
layout = QVBoxLayout()
layout.addWidget(search_field)
layout.addWidget(tree)

main_window.setLayout(layout)
main_window.resize(availableGeometry.width() // 2, availableGeometry.height() // 2)
tree.setColumnWidth(0, main_window.width() // 3)

main_window.setWindowTitle("Dir View")
main_window.show()

sys.exit(app.exec_())

