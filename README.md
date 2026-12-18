<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hexlet-vagrant">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Виртуальная машина для работы с Vagrant

[![Check](https://github.com/hexlet-components/hexlet-vagrant/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/hexlet-vagrant/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hexlet-vagrant), образовательного проекта.

Self study from Vagrant basics course

Виртуальная машина для курса. `setup.sh` ставит внутрь неё Node, pnpm и PostgreSQL, дальше приложение разворачивается уже внутри.

## Как пользоваться

Урок `250-working-process` просит склонировать [js-fastify-blog](https://github.com/hexlet-components/js-fastify-blog) в эту директорию и развернуть по инструкции из его README:

```bash
git clone https://github.com/hexlet-components/js-fastify-blog
rm -rf js-fastify-blog/.git

vagrant up          # поднимет машину и выполнит setup.sh
make app-test       # тесты приложения внутри машины
make app-start      # запуск приложения внутри машины
```

Готовой копии приложения здесь намеренно нет: раньше она лежала в репозитории снимком и разошлась с оригиналом настолько, что вводила в заблуждение. Клон делает сам студент, и получает актуальную версию.
