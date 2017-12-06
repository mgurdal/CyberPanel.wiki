## Genel Mimari
> Projenin tüm parçaları docker containerleri içerisinde çalışır ve nginx üzerinden haberleşir
> Proje 3 temel bölümden oluşmakta:
* Front-end
* Back-end
* Database

## Front-end
> Front-end REST APIyi kullanarak back-end ile haberleşir
> Kullanılan teknolojiler:
* React -> web framework
* Redux -> state managemet
* axios -> async http lib
* react-router
* styled-components -> resuable stateless react components
* flexbox -> css
* react-table -> data table

## Back-end
> Verileri REST API üzerinden sunar.
> Kullanılan teknolojiler:
* Django -> web framework
* djangorestframework -> model serializer & restfull view generator
* gunicorn (not implemented yet)

## Database
> Kullanılan teknolojiler:
* postgres