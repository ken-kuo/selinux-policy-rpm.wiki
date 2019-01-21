
`int down_read_trylock(struct rw_semaphore *sem)`
`{`
    `int ret = __down_read_trylock(sem);`

    `if (ret == 1) {`
        `rwsem_acquire_read(&sem->dep_map, 0, 1, _RET_IP_);`
        `rwsem_set_reader_owned(sem);`
    `}`
    `return ret;`
`}`
