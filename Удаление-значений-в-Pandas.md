    #удаляем из оригинально датасета все 28 февраля
    data.drop(data[condition28].index, inplace=True)